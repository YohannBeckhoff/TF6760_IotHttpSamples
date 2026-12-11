TF6760 - 🌦️ Intégration OpenWeatherMap (HTTP-JSON)

> [!info] Résumé Ce projet TwinCAT 3 interroge l'API météo **OpenWeatherMap** (endpoint "Current Weather Data") en HTTPS depuis l'automate, parse la réponse JSON, et remplit une structure `ST_OWM_Data` (température, vent, nébulosité, pluie/neige, lever/coucher du soleil, etc.) exploitable directement en ST — par exemple pour piloter un volet roulant, une régulation de spa, une alerte gel, ou tout autre automatisme sensible à la météo extérieure
> .

## Table des matières

- [[#1. Prérequis]]
- [[#2. Architecture du projet]]
- [[#3. Flux d'exécution]]
- [[#4. Types de données (DUT)]]
- [[#5. Fonctions et Function Block (POU)]]
- [[#6. Guide pas à pas d'implémentation]]
- [[#7. Points d'attention et pièges connus]]
- [[#8. Sécurité]]
- [[#9. Current Weather Data vs One Call API 4.0]]
- [[#10. Références]]

---

## 1. Prérequis

### 1.1 Côté TwinCAT

> [!warning] Bibliothèque requise Ce projet utilise les function blocks `FB_IotHttpClient`, `FB_IotHttpRequest` et `FB_JsonDomParser`. Ils sont fournis par la bibliothèque PLC **`Tc3_IotBase`**, activée par la fonction TwinCAT **TF6760 | TC3 IoT HTTPS/REST** (à ne pas confondre avec TF6701, qui correspond au MQTT — les deux fonctions s'appuient sur la même bibliothèque `Tc3_IotBase`, livrée en standard avec le setup TwinCAT XAE).

Étapes :

1. Dans TwinCAT XAE, ouvrir le nœud **References** de votre projet PLC.
2. Clic droit → **Add Library...**
3. Rechercher `Tc3_IotBase` et l'ajouter.
4. Vérifier que la licence **TF6760** est présente (une version d'essai 7 jours existe si vous testez sans licence définitive).
5. TLS/HTTPS étant utilisé (`api.openweathermap.org` en port 443), aucune bibliothèque supplémentaire n'est nécessaire : la gestion TLS est intégrée à `FB_IotHttpClient` via `ST_IotSocketTls`.

### 1.2 Créer une clé API sur api.openweathermap.org

Le code a besoin d'un **APPID** (clé API) OpenWeatherMap pour s'authentifier. Voici comment l'obtenir :

1. **Créer un compte** : rendez-vous sur [https://home.openweathermap.org/users/sign_up](https://home.openweathermap.org/users/sign_up) et remplissez le formulaire d'inscription (email + mot de passe).
2. **Vérifier votre email** : OpenWeather envoie un email de confirmation. Cliquez sur le lien de vérification. Si vous ne le recevez pas, vous pouvez le renvoyer depuis les paramètres du profil (attendre au moins 1 heure après l'inscription).
3. **Récupérer votre clé API** : une fois l'email vérifié, connectez-vous puis allez dans l'onglet **"API keys"** de votre compte ([https://home.openweathermap.org/api_keys](https://home.openweathermap.org/api_keys)). Une clé par défaut y est déjà générée ; vous pouvez aussi en créer d'autres.
4. **Copier la clé** (une chaîne alphanumérique de type `3ec23126a212e85f60bfd4f9c794156e`) et la reporter dans la variable `sKey` du FB `FB_TestHTTP_Get_openWeatherMapV3` (voir [[#5.6 FB_TestHTTP_Get_openWeatherMapV3|section 5.6]]).

> [!warning] Délai d'activation Une clé fraîchement créée peut mettre **jusqu'à 1 heure** avant d'être pleinement active côté serveur. Si vos premiers appels renvoient une erreur 401 juste après la création, patientez puis réessayez.

> [!tip] Abonnement L'endpoint utilisé par ce projet (`/data/2.5/weather`, "Current Weather Data") est disponible **gratuitement** avec le plan "Free" (60 appels/min, 1 000 000 appels/mois). Aucun abonnement payant n'est nécessaire pour ce code tel qu'il est écrit. Voir la [[#9. Current Weather Data vs One Call API 4.0|section 9]] si vous visez le "One Call API 4.0".

> [!danger] Ne jamais committer une clé API en clair Dans le code source actuel, la clé est codée en dur dans la déclaration du FB (`sKey: STRING(255) :='...'`). C'est pratique pour un test, mais à éviter en production. Voir [[#8. Sécurité]].

---

## 2. Architecture du projet

### 2.1 Arborescence (telle que définie dans le projet PLC)

```
POUs/
├── MAIN                                    (PROGRAM)
└── OpenWeatherMap/
    ├── FB_TestHTTP_Get_openWeatherMapV3     (FUNCTION_BLOCK)
    ├── F_KelvinToCelsius                    (FUNCTION)
    ├── F_Log                                (FUNCTION)
    ├── F_ParseOpenWeatherMapJson            (FUNCTION)
    ├── F_TryGetNumber                       (FUNCTION)
    └── F_TryGetString                       (FUNCTION)

DUTs/
├── ST_OWM_Clouds
├── ST_OWM_Coord
├── ST_OWM_Data          (structure racine)
├── ST_OWM_Main
├── ST_OWM_Sys
├── ST_OWM_WeatherItem
└── ST_OWM_Wind
```

### 2.2 Rôle de chaque brique

|POU / DUT|Rôle|
|---|---|
|`MAIN`|Instancie le client HTTP et le FB de requête, déclenche l'appel avec `bGetOpenWeatherMap`|
|`FB_TestHTTP_Get_openWeatherMapV3`|Construit l'URI, envoie la requête HTTP GET, récupère la réponse, déclenche le parsing JSON|
|`F_ParseOpenWeatherMapJson`|Parcourt le DOM JSON et remplit une structure `ST_OWM_Data` fortement typée|
|`F_TryGetNumber` / `F_TryGetString`|Fonctions "helper" génériques et sûres pour lire un champ JSON (gèrent l'absence de champ / mauvais type)|
|`F_KelvinToCelsius`|Conversion Kelvin → Celsius|
|`F_Log`|Wrapper autour de `ADSLOGSTR` pour tracer les erreurs de parsing dans le logger ADS|
|`ST_OWM_Data`|Structure racine reçue en sortie de `FB_TestHTTP_Get_openWeatherMapV3.stWeatherData`|

---

## 3. Flux d'exécution

```mermaid
flowchart TD
    A[MAIN: bGetOpenWeatherMap = TRUE] --> B{fbHttpClientOpenWeatherMap.bConfigured ?}
    B -- Non --> C[Configurer nHostPort=443 + TLS bNoServerCertCheck]
    C --> B
    B -- Oui --> D[FB_TestHTTP_Get_openWeatherMapV3]
    D --> E["nState=0: front montant sur bSend"]
    E --> F["Construction URI /data/2.5/weather?lat=..&lon=..&APPID=.."]
    F --> G["fbRequest.SendRequest(...)"]
    G --> H["nState=1: attente bBusy=FALSE"]
    H --> I{"Statut HTTP 2xx et pas d'erreur ?"}
    I -- Oui --> J["GetJsonDomContent -> jsonDoc"]
    J --> K["F_ParseOpenWeatherMapJson(fbJson, jsonDoc)"]
    K --> L["stWeatherData.bValid = TRUE"]
    I -- Non --> M["bError=TRUE / nErrCount++"]
    L --> N["Retour nState=0"]
    M --> N
    N --> A
```

### Machine à états de `FB_TestHTTP_Get_openWeatherMapV3`

|État (`nState`)|Comportement|
|---|---|
|`0`|Idle. Sur front montant de `bSend` (via `R_TRIG`), construit l'URI avec `lat`, `lon`, `APPID`, envoie la requête via `fbRequest.SendRequest()` et passe en état `1`|
|`1`|Attend la fin de la requête (`fbRequest.bBusy = FALSE`). Si le code HTTP est 2xx et sans erreur transport, récupère le DOM JSON et lance le parsing. Repasse en `0` dans tous les cas|

---

## 4. Types de données (DUT)

> [!tip] Où les créer dans TwinCAT Clic droit sur **DUTs** dans l'arbre du projet PLC → **Add** → **DUT...** → choisir "Structure" → coller le code de chaque type ci-dessous.

### 4.1 ST_OWM_Coord

Coordonnées géographiques renvoyées par l'API (rappel de la requête).

```pascal
TYPE ST_OWM_Coord :
STRUCT
	fLon				: LREAL;
	fLat				: LREAL;
END_STRUCT
END_TYPE
```

### 4.2 ST_OWM_WeatherItem

Un élément du tableau `weather[]` de l'API (condition météo générale : "Clear", "Rain", "Clouds"...).

```pascal
TYPE ST_OWM_WeatherItem :
STRUCT
	nId					: UDINT;		// ex: 800 = ciel dégagé
	sMain				: STRING(50);	// ex: "Clear", "Rain", "Clouds"
	sDescription		: STRING(100);	// ex: "ciel dégagé"
	sIcon				: STRING(10);	// ex: "01d"
END_STRUCT
END_TYPE
```

### 4.3 ST_OWM_Main

Bloc "main" : températures, pression, humidité.

```pascal
TYPE ST_OWM_Main :
STRUCT
	fTemp				: LREAL;		// Kelvin par défaut (voir note en fin de fichier)
	fFeelsLike			: LREAL;
	fTempMin			: LREAL;
	fTempMax			: LREAL;
	fTempCelsius		: LREAL;		// Conversion en degrés Celsius
	fFeelsLikeCelsius	: LREAL;
	fTempMinCelsius		: LREAL;
	fTempMaxCelsius		: LREAL;
	nPressure			: UDINT;		// hPa
	nHumidity			: UDINT;		// %
	nSeaLevel			: UDINT;		// hPa, optionnel
	nGrndLevel			: UDINT;		// hPa, optionnel
END_STRUCT
END_TYPE
```

### 4.4 ST_OWM_Wind

```pascal
TYPE ST_OWM_Wind :
STRUCT
	fSpeed				: LREAL;		// m/s
	nDeg				: UDINT;		// degrés
	fGust				: LREAL;		// m/s, optionnel
END_STRUCT
END_TYPE
```

### 4.5 ST_OWM_Clouds

```pascal
TYPE ST_OWM_Clouds :
STRUCT
		nAll				: UDINT;		// % de couverture nuageuse

END_STRUCT
END_TYPE
```

### 4.6 ST_OWM_Sys

Informations pays / lever-coucher du soleil.

```pascal
TYPE ST_OWM_Sys :
STRUCT
	nType				: UDINT;
	nId					: UDINT;
	sCountry			: STRING(5);	// ex: "DE"
	tSunrise			: UDINT;		// timestamp UNIX
	tSunset				: UDINT;		// timestamp UNIX
END_STRUCT
END_TYPE
```

### 4.7 ST_OWM_Data

**Structure racine** — celle exposée en sortie du FB (`stWeatherData`). Elle regroupe tous les sous-types ci-dessus.

> [!warning] Ordre de création `ST_OWM_Data` référence les 6 autres DUT (`ST_OWM_Coord`, `ST_OWM_WeatherItem`, `ST_OWM_Main`, `ST_OWM_Wind`, `ST_OWM_Clouds`, `ST_OWM_Sys`). **Créez-les d'abord**, sinon TwinCAT refusera de compiler `ST_OWM_Data` (types inconnus).

```pascal
TYPE ST_OWM_Data :
STRUCT
	bValid				: BOOL;			// TRUE si le parsing a réussi
	stCoord				: ST_OWM_Coord;
	aWeather			: ARRAY[0..2] OF ST_OWM_WeatherItem;
	nWeatherCount		: UDINT;
	sBase				: STRING(20);
	stMain				: ST_OWM_Main;
	nVisibility			: UDINT;		// mètres
	stWind				: ST_OWM_Wind;
	stClouds			: ST_OWM_Clouds;
	bHasRain			: BOOL;
	fRain1h				: LREAL;		// mm sur 1h, si présent
	bHasSnow			: BOOL;
	fSnow1h				: LREAL;		// mm sur 1h, si présent
	tDt					: UDINT;		// timestamp UNIX de la mesure
	stSys				: ST_OWM_Sys;
	nTimezone			: DINT;			// décalage en secondes / UTC
	nCityId				: UDINT;
	sCityName			: STRING(100);
	nCod				: UDINT;		// code retour (200 = OK)
END_STRUCT
END_TYPE
```

---

## 5. Fonctions et Function Block (POU)

> [!tip] Où les créer dans TwinCAT Clic droit sur **POUs** → **Add** → **POU...** → choisir le bon type (Function / Function Block / Program) → coller le code. Respectez l'ordre ci-dessous : les fonctions "de base" doivent exister avant les fonctions qui les appellent.

### 5.1 F_KelvinToCelsius

Simple conversion, utilisée par le parser pour remplir les champs `*Celsius` de `ST_OWM_Main`.

```pascal
FUNCTION F_KelvinToCelsius : Lreal
VAR_INPUT
	fKelvin				: LREAL;
END_VAR
VAR
END_VAR
```

```pascal
F_KelvinToCelsius := fKelvin - 273.15;
```

### 5.2 F_Log

Wrapper de traçage : envoie un message dans le logger ADS (visible dans le TwinCAT Event Log / TcEventLogger) à chaque champ JSON manquant ou incohérent.

```pascal
FUNCTION F_Log : DINT
VAR_INPUT
	sMessage:String;
END_VAR
VAR
END_VAR
```

```pascal
F_Log:=ADSLOGSTR( msgCtrlMask := ADSLOG_MSGTYPE_HINT , msgFmtStr := 'PLC Msg.: %s', strArg := sMessage);
```

### 5.3 F_TryGetNumber

Fonction générique et **sûre** pour lire un champ numérique JSON quel que soit son type réel (entier ou flottant), avec journalisation automatique en cas d'absence ou d'erreur de type.

```pascal
FUNCTION F_TryGetNumber : Lreal
// Lit un champ numerique quel que soit son type JSON reel (Integer
// ou Double), et journalise une erreur via F_Log si le champ est
// absent ou n'est pas un nombre.
VAR_IN_OUT
	fbJson				: FB_JsonDomParser;
END_VAR
VAR_INPUT
	jsonParent			: SJsonValue;
	sFieldName			: STRING(50);	// nom du champ JSON, ex: 'humidity'
	sFullPath			: STRING(80);	// chemin complet pour le log, ex: 'main.humidity'
END_VAR
VAR_OUTPUT
	bFound				: BOOL;
END_VAR
VAR
	jsonVal				: SJsonValue;
	diLogRes			: DINT;
END_VAR
```

```pascal
bFound := FALSE;
F_TryGetNumber := 0.0;

IF fbJson.HasMember(jsonParent, sFieldName) THEN
	jsonVal := fbJson.FindMember(jsonParent, sFieldName);
	IF fbJson.IsInt(jsonVal) THEN
		F_TryGetNumber := fbJson.GetInt(jsonVal);
		bFound := TRUE;
	ELSIF fbJson.IsDouble(jsonVal) THEN
		F_TryGetNumber := fbJson.GetDouble(jsonVal);
		bFound := TRUE;
	ELSE
		diLogRes := F_Log(sMessage := CONCAT(sFullPath, ' erreur'));
	END_IF
ELSE
	diLogRes := F_Log(sMessage := CONCAT(sFullPath, ' absent'));
END_IF
```

### 5.4 F_TryGetString

Équivalent de `F_TryGetNumber` pour les champs texte.

```pascal
FUNCTION F_TryGetString  : string(100)
VAR_IN_OUT
	fbJson				: FB_JsonDomParser;
END_VAR
VAR_INPUT
	jsonParent			: SJsonValue;
	sFieldName			: STRING(50);
	sFullPath			: STRING(80);
END_VAR
VAR_OUTPUT
	bFound				: BOOL;
END_VAR
VAR
	jsonVal				: SJsonValue;
	diLogRes			: DINT;
END_VAR
```

```pascal
bFound := FALSE;
F_TryGetString := '';

IF fbJson.HasMember(jsonParent, sFieldName) THEN
	jsonVal := fbJson.FindMember(jsonParent, sFieldName);
	IF fbJson.IsString(jsonVal) THEN
		F_TryGetString := fbJson.GetString(jsonVal);
		bFound := TRUE;
	ELSE
		diLogRes := F_Log(sMessage := CONCAT(sFullPath, ' erreur'));
	END_IF
ELSE
	diLogRes := F_Log(sMessage := CONCAT(sFullPath, ' absent'));
END_IF
```

### 5.5 F_ParseOpenWeatherMapJson

**Cœur du parsing.** Prend le DOM JSON (`jsonDoc`) déjà chargé dans `fbJson`, et remplit chaque champ de `ST_OWM_Data` en s'appuyant sur `F_TryGetNumber` / `F_TryGetString`. Chaque bloc (`coord`, `weather`, `main`, `wind`, `rain`, `snow`, `clouds`, `sys`...) est traité indépendamment, avec un log si le bloc est absent (sauf pour les champs réellement optionnels comme `rain`/`snow`/`sea_level`/`grnd_level`/`gust`).

```pascal
FUNCTION F_ParseOpenWeatherMapJson : ST_OWM_Data
VAR_IN_OUT
	fbJson				: FB_JsonDomParser;
END_VAR
VAR_INPUT
	jsonDoc				: SJsonValue;
END_VAR
VAR
	jsonCoord			: SJsonValue;
	jsonMain			: SJsonValue;
	jsonWind			: SJsonValue;
	jsonClouds			: SJsonValue;
	jsonSys				: SJsonValue;
	jsonRain			: SJsonValue;
	jsonSnow			: SJsonValue;
	jsonWeatherArr		: SJsonValue;
	jsonWeatherElem		: SJsonValue;
	nArraySize			: UDINT;
	i					: UDINT;
	stResult			: ST_OWM_Data;
	bFound				: BOOL;
	fVal				: LREAL;
	sVal				: STRING(100);
	sIdxPath			: STRING(20);
	diLogRes			: DINT;
	jsonArr: INT;
	nIdx: INT;
END_VAR
```

```pascal
stResult.bValid := FALSE;

IF jsonDoc = 0 THEN
	diLogRes := F_Log(sMessage := 'jsonDoc erreur');
	F_ParseOpenWeatherMapJson := stResult;
	RETURN;
END_IF

// --- coord ---
IF fbJson.HasMember(jsonDoc, 'coord') THEN
	jsonCoord := fbJson.FindMember(jsonDoc, 'coord');

	fVal := F_TryGetNumber(fbJson := fbJson, jsonParent := jsonCoord, sFieldName := 'lon', sFullPath := 'coord.lon', bFound => bFound);
	IF bFound THEN stResult.stCoord.fLon := fVal; END_IF

	fVal := F_TryGetNumber(fbJson := fbJson, jsonParent := jsonCoord, sFieldName := 'lat', sFullPath := 'coord.lat', bFound => bFound);
	IF bFound THEN stResult.stCoord.fLat := fVal; END_IF
ELSE
	diLogRes := F_Log(sMessage := 'coord absent');
END_IF

// --- weather (tableau d'objets) ---
IF fbJson.HasMember(jsonDoc, 'weather') THEN
	jsonWeatherArr := fbJson.FindMember(jsonDoc, 'weather');
	IF fbJson.IsArray(jsonWeatherArr) THEN
		nArraySize := fbJson.GetArraySize(jsonWeatherArr);
		IF nArraySize > 2 THEN
			nArraySize := 2; // limite de securite (tableau ST_OWM_Data.aWeather[0..2])
		END_IF
		stResult.nWeatherCount := nArraySize;
		FOR i := 0 TO nArraySize - 1 DO
			jsonWeatherElem := fbJson.GetArrayValueByIdx(jsonWeatherArr,i);
			
			sIdxPath := CONCAT('weather[', CONCAT(TO_STRING(i), ']'));

			fVal := F_TryGetNumber(fbJson := fbJson, jsonParent := jsonWeatherElem, sFieldName := 'id', sFullPath := CONCAT(sIdxPath, '.id'), bFound => bFound);
			IF bFound THEN stResult.aWeather[i].nId := TRUNC(fVal); END_IF

			sVal := F_TryGetString(fbJson := fbJson, jsonParent := jsonWeatherElem, sFieldName := 'main', sFullPath := CONCAT(sIdxPath, '.main'), bFound => bFound);
			IF bFound THEN stResult.aWeather[i].sMain := sVal; END_IF

			sVal := F_TryGetString(fbJson := fbJson, jsonParent := jsonWeatherElem, sFieldName := 'description', sFullPath := CONCAT(sIdxPath, '.description'), bFound => bFound);
			IF bFound THEN stResult.aWeather[i].sDescription := sVal; END_IF

			sVal := F_TryGetString(fbJson := fbJson, jsonParent := jsonWeatherElem, sFieldName := 'icon', sFullPath := CONCAT(sIdxPath, '.icon'), bFound => bFound);
			IF bFound THEN stResult.aWeather[i].sIcon := sVal; END_IF
		END_FOR
	ELSE
		diLogRes := F_Log(sMessage := 'weather erreur');
	END_IF
ELSE
	diLogRes := F_Log(sMessage := 'weather absent');
END_IF

// --- base ---
sVal := F_TryGetString(fbJson := fbJson, jsonParent := jsonDoc, sFieldName := 'base', sFullPath := 'base', bFound => bFound);
IF bFound THEN stResult.sBase := sVal; END_IF

// --- main ---
IF fbJson.HasMember(jsonDoc, 'main') THEN
	jsonMain := fbJson.FindMember(jsonDoc, 'main');

	fVal := F_TryGetNumber(fbJson := fbJson, jsonParent := jsonMain, sFieldName := 'temp', sFullPath := 'main.temp', bFound => bFound);
	IF bFound THEN 
		stResult.stMain.fTemp := fVal; 
		stResult.stMain.fTempCelsius := F_KelvinToCelsius(fVal);
	END_IF

	fVal := F_TryGetNumber(fbJson := fbJson, jsonParent := jsonMain, sFieldName := 'feels_like', sFullPath := 'main.feels_like', bFound => bFound);
	IF bFound THEN
	 stResult.stMain.fFeelsLike := fVal; 
	 stResult.stMain.fFeelsLikeCelsius := F_KelvinToCelsius(fVal);
	END_IF

	fVal := F_TryGetNumber(fbJson := fbJson, jsonParent := jsonMain, sFieldName := 'temp_min', sFullPath := 'main.temp_min', bFound => bFound);
	IF bFound THEN 
		stResult.stMain.fTempMin := fVal; 
		stResult.stMain.fTempMinCelsius := F_KelvinToCelsius(fVal);
	END_IF

	fVal := F_TryGetNumber(fbJson := fbJson, jsonParent := jsonMain, sFieldName := 'temp_max', sFullPath := 'main.temp_max', bFound => bFound);
	IF bFound THEN 
		stResult.stMain.fTempMax := fVal; 
		stResult.stMain.fTempMaxCelsius := F_KelvinToCelsius(fVal);
	END_IF

	fVal := F_TryGetNumber(fbJson := fbJson, jsonParent := jsonMain, sFieldName := 'pressure', sFullPath := 'main.pressure', bFound => bFound);
	IF bFound THEN stResult.stMain.nPressure := TRUNC(fVal); END_IF

	fVal := F_TryGetNumber(fbJson := fbJson, jsonParent := jsonMain, sFieldName := 'humidity', sFullPath := 'main.humidity', bFound => bFound);
	IF bFound THEN stResult.stMain.nHumidity := TRUNC(fVal); END_IF

	// sea_level / grnd_level sont optionnels dans le JSON -> pas de log si absents
	IF fbJson.HasMember(jsonMain, 'sea_level') THEN
		fVal := F_TryGetNumber(fbJson := fbJson, jsonParent := jsonMain, sFieldName := 'sea_level', sFullPath := 'main.sea_level', bFound => bFound);
		IF bFound THEN stResult.stMain.nSeaLevel := TRUNC(fVal); END_IF
	END_IF
	IF fbJson.HasMember(jsonMain, 'grnd_level') THEN
		fVal := F_TryGetNumber(fbJson := fbJson, jsonParent := jsonMain, sFieldName := 'grnd_level', sFullPath := 'main.grnd_level', bFound => bFound);
		IF bFound THEN stResult.stMain.nGrndLevel := TRUNC(fVal); END_IF
	END_IF
ELSE
	diLogRes := F_Log(sMessage := 'main absent');
END_IF

// --- visibility ---
fVal := F_TryGetNumber(fbJson := fbJson, jsonParent := jsonDoc, sFieldName := 'visibility', sFullPath := 'visibility', bFound => bFound);
IF bFound THEN stResult.nVisibility := TRUNC(fVal); END_IF

// --- wind ---
IF fbJson.HasMember(jsonDoc, 'wind') THEN
	jsonWind := fbJson.FindMember(jsonDoc, 'wind');

	fVal := F_TryGetNumber(fbJson := fbJson, jsonParent := jsonWind, sFieldName := 'speed', sFullPath := 'wind.speed', bFound => bFound);
	IF bFound THEN stResult.stWind.fSpeed := fVal; END_IF

	fVal := F_TryGetNumber(fbJson := fbJson, jsonParent := jsonWind, sFieldName := 'deg', sFullPath := 'wind.deg', bFound => bFound);
	IF bFound THEN stResult.stWind.nDeg := TRUNC(fVal); END_IF

	// gust est optionnel -> pas de log si absent
	IF fbJson.HasMember(jsonWind, 'gust') THEN
		fVal := F_TryGetNumber(fbJson := fbJson, jsonParent := jsonWind, sFieldName := 'gust', sFullPath := 'wind.gust', bFound => bFound);
		IF bFound THEN stResult.stWind.fGust := fVal; END_IF
	END_IF
ELSE
	diLogRes := F_Log(sMessage := 'wind absent');
END_IF

// --- rain (optionnel, absent si pas de pluie -> pas de log si absent) ---
IF fbJson.HasMember(jsonDoc, 'rain') THEN
	jsonRain := fbJson.FindMember(jsonDoc, 'rain');
	IF fbJson.HasMember(jsonRain, '1h') THEN
		fVal := F_TryGetNumber(fbJson := fbJson, jsonParent := jsonRain, sFieldName := '1h', sFullPath := 'rain.1h', bFound => bFound);
		IF bFound THEN
			stResult.fRain1h := fVal;
			stResult.bHasRain := TRUE;
		END_IF
	END_IF
END_IF

// --- snow (optionnel, absent si pas de neige -> pas de log si absent) ---
IF fbJson.HasMember(jsonDoc, 'snow') THEN
	jsonSnow := fbJson.FindMember(jsonDoc, 'snow');
	IF fbJson.HasMember(jsonSnow, '1h') THEN
		fVal := F_TryGetNumber(fbJson := fbJson, jsonParent := jsonSnow, sFieldName := '1h', sFullPath := 'snow.1h', bFound => bFound);
		IF bFound THEN
			stResult.fSnow1h := fVal;
			stResult.bHasSnow := TRUE;
		END_IF
	END_IF
END_IF

// --- clouds ---
IF fbJson.HasMember(jsonDoc, 'clouds') THEN
	jsonClouds := fbJson.FindMember(jsonDoc, 'clouds');
	fVal := F_TryGetNumber(fbJson := fbJson, jsonParent := jsonClouds, sFieldName := 'all', sFullPath := 'clouds.all', bFound => bFound);
	IF bFound THEN stResult.stClouds.nAll := TRUNC(fVal); END_IF
ELSE
	diLogRes := F_Log(sMessage := 'clouds absent');
END_IF

// --- dt ---
fVal := F_TryGetNumber(fbJson := fbJson, jsonParent := jsonDoc, sFieldName := 'dt', sFullPath := 'dt', bFound => bFound);
IF bFound THEN stResult.tDt := TRUNC(fVal); END_IF

// --- sys ---
IF fbJson.HasMember(jsonDoc, 'sys') THEN
	jsonSys := fbJson.FindMember(jsonDoc, 'sys');

	fVal := F_TryGetNumber(fbJson := fbJson, jsonParent := jsonSys, sFieldName := 'type', sFullPath := 'sys.type', bFound => bFound);
	IF bFound THEN stResult.stSys.nType := TRUNC(fVal); END_IF

	fVal := F_TryGetNumber(fbJson := fbJson, jsonParent := jsonSys, sFieldName := 'id', sFullPath := 'sys.id', bFound => bFound);
	IF bFound THEN stResult.stSys.nId := TRUNC(fVal); END_IF

	sVal := F_TryGetString(fbJson := fbJson, jsonParent := jsonSys, sFieldName := 'country', sFullPath := 'sys.country', bFound => bFound);
	IF bFound THEN stResult.stSys.sCountry := sVal; END_IF

	fVal := F_TryGetNumber(fbJson := fbJson, jsonParent := jsonSys, sFieldName := 'sunrise', sFullPath := 'sys.sunrise', bFound => bFound);
	IF bFound THEN stResult.stSys.tSunrise := TRUNC(fVal); END_IF

	fVal := F_TryGetNumber(fbJson := fbJson, jsonParent := jsonSys, sFieldName := 'sunset', sFullPath := 'sys.sunset', bFound => bFound);
	IF bFound THEN stResult.stSys.tSunset := TRUNC(fVal); END_IF
ELSE
	diLogRes := F_Log(sMessage := 'sys absent');
END_IF

// --- timezone ---
fVal := F_TryGetNumber(fbJson := fbJson, jsonParent := jsonDoc, sFieldName := 'timezone', sFullPath := 'timezone', bFound => bFound);
IF bFound THEN stResult.nTimezone := TRUNC(fVal); END_IF

// --- id (identifiant ville) ---
fVal := F_TryGetNumber(fbJson := fbJson, jsonParent := jsonDoc, sFieldName := 'id', sFullPath := 'id', bFound => bFound);
IF bFound THEN stResult.nCityId := TRUNC(fVal); END_IF

// --- name ---
sVal := F_TryGetString(fbJson := fbJson, jsonParent := jsonDoc, sFieldName := 'name', sFullPath := 'name', bFound => bFound);
IF bFound THEN stResult.sCityName := sVal; END_IF

// --- cod ---
fVal := F_TryGetNumber(fbJson := fbJson, jsonParent := jsonDoc, sFieldName := 'cod', sFullPath := 'cod', bFound => bFound);
IF bFound THEN stResult.nCod := TRUNC(fVal); END_IF

stResult.bValid := TRUE;
F_ParseOpenWeatherMapJson := stResult;
```

> [!warning] Nom de méthode à vérifier (GetArrayValueByIdx) Le code utilise `fbJson.GetArrayValueByIdx(jsonWeatherArr, i)` pour lire un élément du tableau `weather[]`. Selon votre version de `Tc3_IotBase`, cette méthode peut porter un nom légèrement différent. Dans l'éditeur TwinCAT, tapez `fbJson.` puis regardez l'IntelliSense (Ctrl+Espace) pour confirmer le nom exact de la méthode d'accès à un élément de tableau JSON, et remplacez-le si besoin à la ligne concernée.

### 5.6 FB_TestHTTP_Get_openWeatherMapV3

Function Block principal : construit la requête, l'envoie, récupère et parse la réponse. Fonctionne en machine à états (2 étapes) pilotée par un front montant sur `bSend`.

> [!danger] Remplacer la clé API Remplacez la valeur de `sKey` par **votre propre clé** obtenue en [[#1.2 Créer une clé API sur api.openweathermap.org|section 1.2]]. La clé présente dans le code d'origine est un exemple et ne doit pas être réutilisée telle quelle.

```pascal
FUNCTION_BLOCK FB_TestHTTP_Get_openWeatherMapV3

VAR_INPUT
	bSend				: BOOL;
	lrLat: LREAL := 51.88;
	lrLon: LREAL := 8.47;
END_VAR
VAR_IN_OUT
	fbClient			: FB_IotHttpClient;
END_VAR
VAR_OUTPUT
	bBusy				: BOOL;
	bError				: BOOL;
	stWeatherData		: ST_OWM_Data;		// <-- structure complete en sortie
END_VAR
VAR
	fbRequest			: FB_IotHttpRequest;
	fbJson				: FB_JsonDomParser;
	nState				: UDINT;
	RisingEdge			: R_TRIG;

	bGetContentResult	: BOOL;
	sContent			: STRING(1023);

	bGetJsonResult		: BOOL;
	jsonDoc				: SJsonValue;

	nReqCount			: UDINT;
	nResCount			: UDINT;
	nValidResCount		: UDINT;
	nErrCount			: UDINT;
	sRequete: STRING:='/data/2.5/weather?lat=51.88&lon=8.47&APPID=VOTRE_CLE_API_ICI';


	sKey: STRING(255) :='VOTRE_CLE_API_ICI';
END_VAR
```

```pascal
RisingEdge(CLK := bSend);
CASE nState OF
0:
	IF RisingEdge.Q THEN
		sRequete:='/data/2.5/weather?lat=';
		sRequete:=CONCAT(sRequete,TO_STRING(lrLat));
		sRequete:=CONCAT(sRequete,'&lon=');
		sRequete:=CONCAT(sRequete,TO_STRING(lrLon));
		sRequete:=CONCAT(sRequete,'&APPID=');
		sRequete:=CONCAT(sRequete,sKey);
		
		IF fbRequest.SendRequest(sUri := sRequete, fbClient := fbClient, eRequestType := ETcIotHttpRequestType.HTTP_GET, 0, 0, 0) THEN
			nState := 1;
			nReqCount := nReqCount + 1;
			bBusy := TRUE;
			bError := FALSE;
		END_IF
	END_IF

1:
	IF NOT fbRequest.bBusy THEN
		bError := TRUE;
		IF NOT fbRequest.bError THEN
			IF fbRequest.nStatusCode >= 200 AND fbRequest.nStatusCode < 300 THEN
				jsonDoc := fbRequest.GetJsonDomContent(fbJson);
				IF jsonDoc <> 0 THEN
					stWeatherData := F_ParseOpenWeatherMapJson(fbJson := fbJson, jsonDoc := jsonDoc);
					IF stWeatherData.bValid THEN
						bError := FALSE;
						IF stWeatherData.stCoord.fLon = lrLon THEN
							nValidResCount := nValidResCount + 1;
						END_IF
					END_IF
				END_IF
				nResCount := nResCount + 1;
			END_IF
		END_IF
		nState := 0;
		bBusy := FALSE;
		IF bError THEN
			nErrCount := nErrCount + 1;
		END_IF
	END_IF
END_CASE
```

**Notes intégrées dans le code source d'origine (conservées ici) :**

1. **Kelvin par défaut** : l'API renvoie les températures en Kelvin (ex : 290.5). Pour obtenir directement du Celsius depuis l'API, ajoutez `&units=metric` en fin de `sUri` (ex : `/data/2.5/weather?lat=51.88&lon=8.47&APPID=...&units=metric`). Sinon, la conversion est déjà faite côté PLC via `F_KelvinToCelsius`.
2. **Champs optionnels** : `rain`, `snow`, `sea_level`, `grnd_level`, `gust` n'apparaissent dans le JSON que si la condition correspondante est présente (pas de `rain` s'il ne pleut pas). C'est pourquoi `bHasRain` / `bHasSnow` existent : ils indiquent si la valeur a effectivement été lue, plutôt que de se fier à une valeur à 0 qui pourrait aussi bien signifier "pas de pluie" que "champ absent".
3. **`sMain` vs `main`** : `ST_OWM_WeatherItem.sMain` correspond au champ JSON `"main"` **à l'intérieur** de l'objet `weather` (ex : "Clouds"), à ne pas confondre avec l'objet racine `"main"` (température, pression, humidité) qui est mappé vers `ST_OWM_Main`.

### 5.7 MAIN

Programme principal : instancie le client HTTP, configure le port et le TLS au démarrage, puis déclenche le FB de requête à chaque cycle.

```pascal
PROGRAM MAIN
VAR
	// trigger command execution for OpenWeatherMap samples 	
	bGetOpenWeatherMap 				: BOOL; 

	fbHttpClientOpenWeatherMap		: FB_IotHttpClient :=(sHostName := 'api.openweathermap.org',
								  	bKeepAlive := TRUE,	tConnectionTimeout := T#10S);

	fbHttpGetOpenWeatherMap			: FB_TestHTTP_Get_openWeatherMapV3;
	
	//Verl(51.88,6.11)	Annecy(45.9,6.11)
	lrLattitude:LREAL:=45.9;
	lrLongitude:LREAL:=6.11;
END_VAR
```

```pascal
// init client parameters at startup
IF NOT fbHttpClientOpenWeatherMap.bConfigured THEN 
	fbHttpClientOpenWeatherMap.nHostPort := 443;
	fbHttpClientOpenWeatherMap.stTLS.bNoServerCertCheck := TRUE;
END_IF

IF fbHttpClientOpenWeatherMap.bConfigured THEN
 	fbHttpGetOpenWeatherMap(bSend := bGetOpenWeatherMap, fbClient := fbHttpClientOpenWeatherMap,lrLat:=lrLattitude,lrLon:=lrLongitude);
END_IF

fbHttpClientOpenWeatherMap.Execute();

fbHttpGetOpenWeatherMap.stWeatherData.sCityName;
```

---

## 6. Guide pas à pas d'implémentation

> [!success] Objectif À la fin de ces étapes, vous devez pouvoir mettre `bGetOpenWeatherMap` à `TRUE` dans MAIN et voir `fbHttpGetOpenWeatherMap.stWeatherData` se remplir avec la météo de votre position.

1. **Créer le projet TwinCAT**
    
    - Ouvrir TwinCAT XAE, créer (ou ouvrir) un projet PLC standard.
2. **Ajouter la bibliothèque `Tc3_IotBase`**
    
    - Clic droit sur **References** → **Add Library...** → rechercher `Tc3_IotBase` → OK.
    - Voir [[#1.1 Côté TwinCAT|section 1.1]].
3. **Créer votre clé API OpenWeatherMap**
    
    - Suivre [[#1.2 Créer une clé API sur api.openweathermap.org|section 1.2]].
4. **Créer les 7 DUT**, dans cet ordre (les dépendances imposent de créer les sous-structures avant `ST_OWM_Data`) : `ST_OWM_Coord` → `ST_OWM_WeatherItem` → `ST_OWM_Main` → `ST_OWM_Wind` → `ST_OWM_Clouds` → `ST_OWM_Sys` → `ST_OWM_Data`.
    
    - Pour chacun : clic droit sur **DUTs** → **Add** → **DUT...** → nommer exactement comme indiqué → coller le code de la [[#4. Types de données (DUT)|section 4]].
5. **Créer les 5 fonctions**, dans cet ordre : `F_Log` → `F_KelvinToCelsius` → `F_TryGetNumber` → `F_TryGetString` → `F_ParseOpenWeatherMapJson`.
    
    - Clic droit sur **POUs** → **Add** → **POU...** → type **Function** → renseigner le type de retour indiqué dans chaque déclaration (`DINT`, `LREAL`, `STRING(100)`, `ST_OWM_Data`) → coller déclaration + code de la [[#5. Fonctions et Function Block (POU)|section 5]].
6. **Créer le Function Block `FB_TestHTTP_Get_openWeatherMapV3`**
    
    - Clic droit sur **POUs** → **Add** → **POU...** → type **Function Block** → coller la déclaration puis le code de la [[#5.6 FB_TestHTTP_Get_openWeatherMapV3|section 5.6]].
    - **Remplacer `sKey` par votre clé API réelle.**
7. **Adapter/créer `MAIN`**
    
    - Coller la déclaration et le code de la [[#5.7 MAIN|section 5.7]].
    - Ajuster `lrLattitude` / `lrLongitude` à votre position (par défaut : Annecy, 45.9 / 6.11).
8. **Compiler le projet** (Build → Build Solution) et corriger les éventuelles erreurs de type ou de nom (voir [[#7. Points d'attention et pièges connus]] pour le point le plus fréquent : `GetArrayValueByIdx`).
    
9. **Activer le mode Free-Run ou démarrer la configuration TwinCAT**, passer en mode RUN.
    
10. **Tester** : dans une vue en ligne (Online) sur `MAIN`, forcer `bGetOpenWeatherMap := TRUE`. Après quelques centaines de millisecondes, inspecter `fbHttpGetOpenWeatherMap.stWeatherData` : `bValid` doit passer à `TRUE`, `sCityName`, `stMain.fTempCelsius`, etc. doivent être renseignés.
    
11. **En cas d'échec**, consulter le TwinCAT Event Logger (les messages `F_Log` y apparaissent, préfixés `PLC Msg.:`) et vérifier :
    
    - que la clé API est active (attendre jusqu'à 1h après création, voir [[#1.2 Créer une clé API sur api.openweathermap.org]]) ;
    - que `fbHttpGetOpenWeatherMap.bError` n'est pas `TRUE` ;
    - le code retenu dans `fbRequest.nStatusCode` (401 = clé invalide/inactive, 429 = quota dépassé, etc.).

---

## 7. Points d'attention et pièges connus

> [!warning] `GetArrayValueByIdx` à confirmer Comme indiqué dans le code source d'origine : le nom exact de la méthode d'accès à un élément d'un tableau JSON peut varier selon la version de `Tc3_IotBase` (`GetArrayValueByIdx` / `GetArrayElem` / `GetArrayElement` / `FindArrayElem`...). Vérifiez via l'IntelliSense de l'éditeur TwinCAT (`fbJson.` puis Ctrl+Espace) et ajustez si nécessaire dans `F_ParseOpenWeatherMapJson`.

> [!warning] Unités de température Par défaut, l'API renvoie les températures en **Kelvin**. Le projet fait la conversion côté PLC (`F_KelvinToCelsius`), mais vous pouvez aussi demander directement du Celsius côté API en ajoutant `&units=metric` à l'URI dans `FB_TestHTTP_Get_openWeatherMapV3`.

> [!warning] Champs optionnels du JSON `rain`, `snow`, `sea_level`, `grnd_level`, `gust` ne sont présents dans la réponse que si la donnée existe réellement (ex : pas de bloc `rain` s'il ne pleut pas à l'instant `dt`). Fiez-vous toujours à `bHasRain` / `bHasSnow` plutôt qu'à une valeur à `0`, qui est ambiguë (pas de pluie _ou_ champ absent).

> [!warning] `sMain` ≠ `main` `ST_OWM_WeatherItem.sMain` (dans le tableau `weather[]`, ex : "Clouds") est différent du bloc racine `"main"` de l'API (température/pression/humidité), mappé vers `ST_OWM_Main`. Ne pas confondre les deux lors de futures évolutions du parser.

> [!warning] Limite du tableau météo `ST_OWM_Data.aWeather` est dimensionné en dur à `ARRAY[0..2]` (3 éléments). Le parser tronque volontairement `nArraySize` à 2 par sécurité si l'API renvoyait plus d'éléments — ce qui est rare pour l'endpoint "Current Weather Data" (généralement 1 seul élément dans `weather[]`).

---

## 8. Sécurité

> [!danger] Points à corriger avant une mise en production
> 
> - **Clé API en dur dans le code** (`sKey`) : à déplacer vers un paramètre non versionné (ex : variable persistante `PERSISTENT`, fichier de configuration séparé, ou variable à saisir manuellement en ligne après déploiement) pour éviter de la publier par mégarde (dépôt Git, partage de projet, capture d'écran).

- Si le projet est versionné (Git, etc.), pensez à retirer la clé de l'historique si elle y a déjà été committée, et à en générer une nouvelle sur OpenWeatherMap au besoin.

> - **`stTLS.bNoServerCertCheck := TRUE`** dans `MAIN` désactive la vérification du certificat serveur TLS. C'est pratique pour lever rapidement un problème de certificat en phase de test, mais cela expose la connexion à un risque d'interception (attaque de type "man-in-the-middle"). Pour une utilisation durable, il est préférable de configurer une vérification de certificat correcte (magasin de certificats TwinCAT / certificat racine de confiance) plutôt que de la désactiver globalement.
> - Le nombre d'appels API est limité par votre abonnement OpenWeatherMap (60 appels/min en gratuit) : évitez de déclencher `bGetOpenWeatherMap` à une cadence trop rapide (ex : cyclique sans temporisation) pour ne pas dépasser le quota et recevoir des erreurs 429.

---

## 9. Current Weather Data vs One Call API 4.0

> [!info] Endpoint utilisé par ce projet Le code de ce projet interroge l'endpoint classique **"Current Weather Data"** : `https://api.openweathermap.org/data/2.5/weather?lat={lat}&lon={lon}&appid={API key}` Cet endpoint est **gratuit** et correspond exactement à la structure JSON que parse `F_ParseOpenWeatherMapJson` (`coord`, `weather[]`, `main`, `wind`, `clouds`, `sys`, `name`, `cod`...).

Vous avez fourni le lien de la documentation **One Call API 4.0** (`https://openweathermap.org/api/one-call-4`). C'est une API **différente**, à connaître si vous souhaitez faire évoluer ce projet :

||Current Weather Data (utilisée ici)|One Call API 4.0|
|---|---|---|
|URL de base|`data/2.5/weather`|`data/4.0/onecall/current` (+ endpoints dédiés pour prévisions minute/15min/heure/jour et alertes)|
|Abonnement|Inclus dans le plan **Free**|Nécessite un abonnement séparé **"One Call by Call"** (1 000 appels/jour gratuits, facturation à l'appel au-delà)|
|Contenu|Météo actuelle uniquement, structure "plate"|Météo actuelle + prévisions minute/15 min/heure/jour + alertes officielles, réponse imbriquée sous `"data": [...]`|
|Compatible avec le parser actuel|✅ Oui|❌ Non — la structure JSON diffère (ex : champs `data[0].temp` au lieu de `main.temp`), `F_ParseOpenWeatherMapJson` devrait être adapté|

**Création de compte et de clé API** : identique dans les deux cas, voir [[#1.2 Créer une clé API sur api.openweathermap.org]]. Seul l'abonnement au produit diffère (le "One Call by Call" se souscrit en plus, depuis la page [Pricing](https://openweathermap.org/price#onecall)).

Si vous souhaitez migrer vers le One Call API 4.0 plus tard, il faudra :

1. Souscrire à l'abonnement "One Call by Call" (1 000 appels/jour gratuits inclus).
2. Modifier `sRequete` dans `FB_TestHTTP_Get_openWeatherMapV3` pour pointer vers `/data/4.0/onecall/current?lat=...&lon=...&appid=...`.
3. Adapter `F_ParseOpenWeatherMapJson` (et potentiellement les DUT) à la nouvelle structure JSON imbriquée sous `"data"`.

---

## 10. Références

- Documentation officielle OpenWeatherMap — One Call API 4.0 : https://openweathermap.org/api/one-call-4?collection=one_call_api
- OpenWeatherMap — Current Weather Data (endpoint utilisé par ce projet) : https://openweathermap.org/current
- OpenWeatherMap — création et gestion des clés API : https://home.openweathermap.org/api_keys
- OpenWeatherMap — FAQ (activation de clé, quotas, erreurs) : https://openweathermap.org/faq
- Beckhoff InfoSys — TF6760 TC3 IoT HTTPS/REST (`FB_IotHttpClient`, `FB_IotHttpRequest`) : https://infosys.beckhoff.com/content/1031/tf6760_tc3_iot_https_rest/
- Beckhoff InfoSys — TF6701 TC3 IoT Communication / `Tc3_IotBase` (`FB_JsonDomParser`) : https://infosys.beckhoff.com/content/1033/tf6701_tc3_iot_communication_mqtt/

---

## Notes personnelles

[[TF6760 - TwinCAT 3 IoT HTTPS-REST]]
https://github.com/YohannBeckhoff/TF6760_IotHttpSamples

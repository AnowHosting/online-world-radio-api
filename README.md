# 📻 Online World Radio API v1

**Free Public API for Online Radio Stations Worldwide**

Access thousands of radio stations with streaming URLs, countries, languages, and categories.

[![Radio API](https://img.shields.io/badge/API-REST%20JSON-green)](https://onlineworldradio.com/api/v1)
[![CORS](https://img.shields.io/badge/CORS-Enabled-blue)](https://onlineworldradio.com)
[![License](https://img.shields.io/badge/License-MIT-yellow)](LICENSE)
[![Auth](https://img.shields.io/badge/Auth-Not%20Required-brightgreen)](https://onlineworldradio.com/api/v1/ping)

---

## 📋 Overview

Public, read-only JSON API for:

- ✅ Radio Stations (with streaming URLs)
- ✅ Countries (with station counts)
- ✅ Languages (Tamil, Hindi, English, etc.)
- ✅ Categories (Music, News, Talk, etc.)
- ✅ Random Station
- ✅ Search & Filters
- ✅ Pagination Support
- ✅ CORS Enabled (works in browsers)
- ✅ No Authentication Required

---

## 🚀 Quick Start

### Base URL
```
https://onlineworldradio.com/api/v1
```

### Health Check
```bash
curl "https://onlineworldradio.com/api/v1/ping"
```

### Response
```json
{
  "ok": true,
  "service": "onlineworldradio.com",
  "version": "v1",
  "time": "2026-03-15T12:00:00Z"
}
```

---

## 🔓 Authentication

**No authentication required!** This is a free, public API.

---

## 📡 API Endpoints

### 1. Health Check
```
GET /api/v1/ping
```

**Response:**
```json
{
  "ok": true,
  "service": "onlineworldradio.com",
  "version": "v1",
  "time": "2026-03-15T12:00:00Z"
}
```

---

### 2. List Countries
```
GET /api/v1/countries
GET /api/v1/countries?q=ind&limit=10
```

**Query Parameters:**
| Param | Description |
|-------|-------------|
| `q` | Search by country name |
| `limit` | Results per page (default: 20) |
| `offset` | Skip results for pagination |

**Response:**
```json
{
  "ok": true,
  "items": [
    {
      "id": 101,
      "name": "India",
      "code": "IN",
      "station_count": 250
    },
    {
      "id": 102,
      "name": "Indonesia",
      "code": "ID",
      "station_count": 180
    }
  ],
  "total": 195
}
```

---

### 3. List Languages
```
GET /api/v1/languages
GET /api/v1/languages?q=tam
```

**Query Parameters:**
| Param | Description |
|-------|-------------|
| `q` | Search by language name |

**Response:**
```json
{
  "ok": true,
  "items": [
    {
      "id": 1,
      "name": "Tamil",
      "code": "ta",
      "station_count": 85
    },
    {
      "id": 2,
      "name": "Hindi",
      "code": "hi",
      "station_count": 120
    }
  ]
}
```

---

### 4. List Categories
```
GET /api/v1/categories
GET /api/v1/categories?q=music
```

**Query Parameters:**
| Param | Description |
|-------|-------------|
| `q` | Search by category name |
| `limit` | Results per page |
| `offset` | Pagination offset |

**Response:**
```json
{
  "ok": true,
  "items": [
    {
      "id": 1,
      "name": "Music",
      "slug": "music",
      "station_count": 500
    },
    {
      "id": 2,
      "name": "News",
      "slug": "news",
      "station_count": 200
    }
  ]
}
```

---

### 5. List Stations (with Filters)
```
GET /api/v1/stations
GET /api/v1/stations?country=IN&language=ta&limit=10&sort=popular
```

**Query Parameters:**
| Param | Description | Example |
|-------|-------------|---------|
| `q` | Search by station name | `q=sun` |
| `country` | Filter by country code | `country=IN` |
| `country_id` | Filter by country ID | `country_id=101` |
| `language` | Filter by language code | `language=ta` |
| `language_id` | Filter by language ID | `language_id=1` |
| `category` | Filter by category slug | `category=music` |
| `category_id` | Filter by category ID | `category_id=1` |
| `tag` | Filter by tag | `tag=pop` |
| `limit` | Results per page (1-100) | `limit=20` |
| `offset` | Pagination offset | `offset=0` |
| `sort` | Sort order | `sort=popular` |

**Sort Options:**
- `popular` - Most popular first
- `recent` - Recently added
- `updated` - Recently updated
- `name` - Alphabetical
- `random` - Random order

**Response:**
```json
{
  "ok": true,
  "items": [
    {
      "id": 123,
      "title": "Sun FM Tamil",
      "slug": "sun-fm-tamil",
      "description": "Best Tamil Music Station",
      "stream_url": "https://stream.example.com/sunfm.mp3",
      "logo": "https://example.com/logo.png",
      "website": "https://sunfm.com",
      "country": {
        "id": 101,
        "name": "India",
        "code": "IN"
      },
      "language": {
        "id": 1,
        "name": "Tamil",
        "code": "ta"
      },
      "categories": [
        {"id": 1, "name": "Music", "slug": "music"}
      ],
      "tags": ["tamil", "pop", "hits"],
      "bitrate": 128,
      "is_active": true,
      "play_count": 5000,
      "created_at": "2025-01-15T10:00:00Z",
      "updated_at": "2026-03-10T08:30:00Z"
    }
  ],
  "total": 85,
  "limit": 20,
  "offset": 0
}
```

---

### 6. Get Single Station
```
GET /api/v1/stations/{id}
GET /api/v1/stations/123
```

**Response:**
```json
{
  "ok": true,
  "item": {
    "id": 123,
    "title": "Sun FM Tamil",
    "slug": "sun-fm-tamil",
    "description": "Best Tamil Music Station",
    "stream_url": "https://stream.example.com/sunfm.mp3",
    "logo": "https://example.com/logo.png",
    "website": "https://sunfm.com",
    "country": {
      "id": 101,
      "name": "India",
      "code": "IN"
    },
    "language": {
      "id": 1,
      "name": "Tamil",
      "code": "ta"
    },
    "categories": [
      {"id": 1, "name": "Music", "slug": "music"}
    ],
    "tags": ["tamil", "pop", "hits"],
    "bitrate": 128,
    "is_active": true,
    "play_count": 5000
  }
}
```

---

### 7. Random Station
```
GET /api/v1/stations/random
```

Returns one random active station.

**Response:**
```json
{
  "ok": true,
  "item": {
    "id": 456,
    "title": "Radio Mirchi",
    "stream_url": "https://stream.example.com/mirchi.mp3",
    ...
  }
}
```

---

### 8. API Stats
```
GET /api/v1/stats
```

**Response:**
```json
{
  "ok": true,
  "stats": {
    "total_stations": 5000,
    "total_countries": 195,
    "total_languages": 50,
    "total_categories": 25,
    "last_updated": "2026-03-15T12:00:00Z"
  }
}
```

---

### 9. Get Page Content
```
GET /api/v1/page/{slug}
GET /api/v1/page/privacy-policy
GET /api/v1/page/about
```

**Response:**
```json
{
  "ok": true,
  "page": {
    "title": "Privacy Policy",
    "slug": "privacy-policy",
    "content": "<p>Privacy policy content...</p>",
    "updated_at": "2026-01-01T00:00:00Z"
  }
}
```

---

## 💻 Code Examples

### JavaScript (Browser)
```javascript
const BASE = 'https://onlineworldradio.com';

// List Tamil stations from India
async function getTamilStations() {
  const response = await fetch(`${BASE}/api/v1/stations?country=IN&language=ta&limit=10`);
  const data = await response.json();
  
  if (data.ok) {
    data.items.forEach(station => {
      console.log(`${station.title}: ${station.stream_url}`);
    });
  }
}

getTamilStations();
```

### JavaScript (Play Radio)
```javascript
const BASE = 'https://onlineworldradio.com';

async function playRandomStation() {
  const response = await fetch(`${BASE}/api/v1/stations/random`);
  const data = await response.json();
  
  if (data.ok) {
    const audio = new Audio(data.item.stream_url);
    audio.play();
    console.log(`Now playing: ${data.item.title}`);
  }
}
```

### PHP
```php
<?php
$base = 'https://onlineworldradio.com';

// Get stations
$url = $base . '/api/v1/stations?country=IN&limit=10';
$response = file_get_contents($url);
$data = json_decode($response, true);

if ($data['ok']) {
    foreach ($data['items'] as $station) {
        echo $station['title'] . ' - ' . $station['stream_url'] . PHP_EOL;
    }
}
?>
```

### Python
```python
import requests

BASE = 'https://onlineworldradio.com'

# Get Tamil stations
response = requests.get(f'{BASE}/api/v1/stations', params={
    'country': 'IN',
    'language': 'ta',
    'limit': 10
})

data = response.json()

if data['ok']:
    for station in data['items']:
        print(f"{station['title']}: {station['stream_url']}")
```

### cURL
```bash
# Health check
curl "https://onlineworldradio.com/api/v1/ping"

# List countries
curl "https://onlineworldradio.com/api/v1/countries?limit=10"

# Search Tamil stations in India
curl "https://onlineworldradio.com/api/v1/stations?country=IN&language=ta&sort=popular"

# Get random station
curl "https://onlineworldradio.com/api/v1/stations/random"
```

### HTML5 Audio Player
```html
<!DOCTYPE html>
<html>
<head>
  <title>Radio Player</title>
</head>
<body>
  <h1>Online Radio Player</h1>
  <div id="station-name">Loading...</div>
  <audio id="player" controls></audio>
  <button onclick="loadRandom()">Random Station</button>

  <script>
    const BASE = 'https://onlineworldradio.com';
    
    async function loadRandom() {
      const res = await fetch(`${BASE}/api/v1/stations/random`);
      const data = await res.json();
      
      if (data.ok) {
        document.getElementById('station-name').textContent = data.item.title;
        document.getElementById('player').src = data.item.stream_url;
        document.getElementById('player').play();
      }
    }
    
    loadRandom();
  </script>
</body>
</html>
```

---

## ❌ Error Responses

### 400 Bad Request
```json
{
  "ok": false,
  "error": "invalid_query"
}
```

### 404 Not Found
```json
{
  "ok": false,
  "error": "not_found"
}
```

### 500 Internal Error
```json
{
  "ok": false,
  "error": "internal"
}
```

---

## 🌐 CORS Support

This API supports CORS (Cross-Origin Resource Sharing):

```
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET, OPTIONS
Access-Control-Allow-Headers: Content-Type
```

Works directly in browsers without proxy!

---

## 📊 Rate Limits

| Type | Limit |
|------|-------|
| Requests | No hard limit (please be polite) |
| Pagination | Max 100 items per request |

---

## 🔗 Use Cases

- 🎵 Build a radio player app
- 📱 Mobile radio streaming app
- 🌐 Radio directory website
- 🤖 Discord/Telegram music bots
- 📊 Radio station analytics
- 🔍 Radio search engine

---

## 🆘 Support

| Method | Contact |
|--------|---------|
| 📱 **WhatsApp** | [+94 77 968 8469](https://wa.me/94779688469) |
| 📧 **Email** | anowhosting@gmail.com |
| 🌐 **Website** | [onlineworldradio.com](https://onlineworldradio.com) |

---

## 👨‍💻 Developer

**Rishi Riswan**

- 📱 WhatsApp: [+94 77 968 8469](https://wa.me/94779688469)
- 📧 Email: anowhosting@gmail.com
- 🌐 Website: [anowhosting.com](https://anowhosting.com)
- 🏢 Hosting: [AnowHosting](https://anowhosting.com)

---

## 📝 Changelog

### v1.0 (March 2026)
- ✅ Initial release
- ✅ Stations, Countries, Languages, Categories
- ✅ Search & Filters
- ✅ Pagination
- ✅ Random station
- ✅ CORS enabled
- ✅ Stats endpoint

---

## 📄 License

MIT License - Free to use for any project.

---

## 🔗 Related APIs

- [Sri Lanka Election API](https://github.com/AnowHosting/sri-lanka-election-api) - Election results API

---

**Made with ❤️ for Radio Lovers**
```

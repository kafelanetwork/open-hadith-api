<!-- 
  📖 Kafela Hadith API - SEO Keywords & Meta Information
  Keywords: Hadith API, Islamic API, Quran API, Islamic texts, REST API, Hadith collections, 
  Sahih Bukhari API, Sahih Muslim API, Islamic data, JSON API, Arabic API, Hadith search, 
  Islamic database, authentic hadith, Islamic app development, Islamic software, 
  Hadith narrator search, Islamic knowledge database, Prophet Muhammad, Islamic teachings,
  Islamic resources, Islamic technology, API documentation, Islamic developer tools,
  Quran Hadith API, Islamic studies, Islamic literature, Islamic research
 -->

<div align="center">
  <a href="https://api.kafela.net">
    <img src="https://api.kafela.net/kafela-dark.png" alt="Kafela Hadith API Logo" width="556" height="338" />
  </a>

  <h1>📖 Kafela Hadith API</h1>

  <p>
    <strong>🚀 The Premier REST API for Authentic Islamic Texts, Hadith Collections & Islamic Knowledge</strong>
  </p>

  <p>
    A fast, reliable, and comprehensive API providing access to verified Hadiths from major collections. 
    Perfect for Islamic apps, research, education, and Islamic software development.
  </p>

  <p>
    <a href="https://api.kafela.net">
      <img src="https://img.shields.io/badge/Base_URL-api.kafela.net-10B981?style=for-the-badge" alt="Base URL" />
    </a>
    <a href="https://github.com/kafelanetwork/open-hadith-api/stargazers">
      <img src="https://img.shields.io/github/stars/kafelanetwork/open-hadith-api?style=for-the-badge&color=FBBF24&logo=github" alt="Stars" />
    </a>
    <a href="https://github.com/kafelanetwork/open-hadith-api/issues">
      <img src="https://img.shields.io/github/issues/kafelanetwork/open-hadith-api?style=for-the-badge&color=EF4444&logo=github" alt="Issues" />
    </a>
    <img src="https://img.shields.io/badge/Status-Online-10B981?style=for-the-badge&logo=statuspage&logoColor=white" alt="Status Online" />
    <img src="https://img.shields.io/badge/Version-v2.0-3B82F6?style=for-the-badge" alt="Version" />
  </p>

  <p>
    <a href="#-quick-start">Quick Start</a>
    •
    <a href="#-endpoints">Endpoints</a>
    •
    <a href="#-use-cases">Use Cases</a>
    •
    <a href="#-contributing-to-documentation">Contributing</a>
    •
    <a href="#-license">License</a>
  </p>
</div>

---

## 🌟 Introduction

Welcome to the **Kafela Hadith API**! This is a modern, high-performance RESTful API providing access to comprehensive collections of Hadiths. Designed specifically for developers, researchers, educators, and Islamic technology organizations, this API delivers authenticated Hadith texts with complete metadata, scholarly gradings, and powerful research capabilities.

> [!TIP]
> **🚀 Base URL:** `https://api.kafela.net`  
> **🔑 Authentication:** Public endpoints require no API key  
> **⚡ Latency:** Blazing fast global infrastructure  

---

## ✨ Key Features

<table>
  <tr>
    <td align="center">
      <img src="https://img.shields.io/badge/⚡-Lightning_Fast-FF6B6B?style=flat-square" alt="Fast" />
      <p><strong>Blazing Fast</strong><br>Powered by global infrastructure for minimal latency worldwide.</p>
    </td>
    <td align="center">
      <img src="https://img.shields.io/badge/📚-Extensive-4ECDC4?style=flat-square" alt="Collections" />
      <p><strong>Extensive Collections</strong><br>Access Sahih al-Bukhari, Sahih Muslim, Sunan Abu Dawud, and more.</p>
    </td>
    <td align="center">
      <img src="https://img.shields.io/badge/🌍-Arabic_&_English-95E1D3?style=flat-square" alt="Languages" />
      <p><strong>Bilingual</strong><br>Features primary texts in authentic Arabic, alongside English translations.</p>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="https://img.shields.io/badge/🔍-Advanced_Search-A8E6CF?style=flat-square" alt="Search" />
      <p><strong>Advanced Search</strong><br>Full-text search by hadith text, narrator, grade, and chapter.</p>
    </td>
    <td align="center">
      <img src="https://img.shields.io/badge/🛠️-Developer_Friendly-FFD3B6?style=flat-square" alt="Developer" />
      <p><strong>Developer Friendly</strong><br>Clean JSON responses, CORS enabled, and well-structured data.</p>
    </td>
    <td align="center">
      <img src="https://img.shields.io/badge/🔄-RESTful-FFAAA5?style=flat-square" alt="REST" />
      <p><strong>RESTful Design</strong><br>Standard HTTP methods and cursor-based pagination.</p>
    </td>
  </tr>
</table>

---

## 🎯 Perfect For

| Use Case | Description |
| :--- | :--- |
| 📱 **Islamic Mobile Apps** | Build Quran companion apps, Islamic learning platforms, prayer reminders with authentic hadiths |
| 🏫 **Islamic Education** | Integrate hadith content into e-learning platforms and Islamic institutions |
| 📖 **Research & Academia** | Access comprehensive hadith collections for Islamic studies and comparative religion research |
| 🤖 **AI & Machine Learning** | Train models on Islamic texts for NLP, sentiment analysis, and Islamic knowledge AI |
| 🔍 **Islamic Search Engines** | Build specialized search engines for Islamic content discovery |

---

## 🚀 Quick Start

No authentication key is required for public endpoints! You can start making requests right away.

### 📍 Example: Get a Random Hadith

<details>
<summary><strong>Using cURL</strong></summary>

```bash
curl -X GET "https://api.kafela.net/v1/hadiths/random" \
     -H "Accept: application/json"
```
</details>

<details>
<summary><strong>Using JavaScript (Fetch)</strong></summary>

```javascript
fetch('https://api.kafela.net/v1/hadiths/random')
  .then(response => response.json())
  .then(data => console.log(data))
  .catch(error => console.error('Error:', error));
```
</details>

<details>
<summary><strong>Using Python (Requests)</strong></summary>

```python
import requests

response = requests.get('https://api.kafela.net/v1/hadiths/random')
print(response.json())
```
</details>

<details>
<summary><strong>Using Node.js (Express)</strong></summary>

```javascript
const express = require('express');
const fetch = require('node-fetch');

const app = express();

app.get('/hadith/random', async (req, res) => {
  try {
    const response = await fetch('https://api.kafela.net/v1/hadiths/random');
    const data = await response.json();
    res.json(data);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

app.listen(3000, () => console.log('Server running on port 3000'));
```
</details>

---

## <a name="-endpoints"></a>📡 Full API Documentation

For the complete interactive documentation, please visit: **[https://api.kafela.net/docs](https://api.kafela.net/docs)**

Below is the complete reference of all available REST endpoints:

### Collections & Books
| Method | Endpoint | Description | Status |
| :--- | :--- | :--- | :---: |
| `GET` | `/v1/collections` | List all available Hadith collections | 🟢 |
| `GET` | `/v1/collections/{collectionName}` | Get metadata and details for a specific collection | 🟢 |
| `GET` | `/v1/collections/{collectionName}/books` | List all books within a specific collection | 🟢 |
| `GET` | `/v1/collections/{collectionName}/books/{bookNumber}` | Get details for a single book | 🟢 |

### Hadiths
| Method | Endpoint | Description | Status |
| :--- | :--- | :--- | :---: |
| `GET` | `/v1/collections/{collectionName}/hadiths` | Get paginated hadiths for an entire collection | 🟢 |
| `GET` | `/v1/collections/{collectionName}/books/{bookNumber}/hadiths` | Get paginated hadiths within a specific book | 🟢 |
| `GET` | `/v1/hadiths/random` | Get a random verified hadith | 🟢 |

### Search
| Method | Endpoint | Description | Status |
| :--- | :--- | :--- | :---: |
| `GET` | `/v1/search?q={query}` | Search across all collections and hadiths | 🟢 |

> [!NOTE]
> The API uses **cursor-based pagination** for listing endpoints to ensure fast queries on large datasets.

---

## 📊 Response Examples

<details>
<summary><strong>Successful Response Example (JSON)</strong></summary>

```json
{
  "success": true,
  "data": {
    "id": "sahih-bukhari-1",
    "text": {
      "arabic": "حدثنا عبدالله بن محمد، عن أبي اليمان، قال: أخبرنا شعيب...",
      "english": "Narrated Abdullah bin Muhammad: Abu Al-Yamaan informed us saying, Shu'aib informed us..."
    },
    "book": {
      "id": "sahih-bukhari",
      "name": "Sahih al-Bukhari",
      "chapters": 97,
      "total_hadiths": 7563
    },
    "chapter": {
      "id": 1,
      "name": "Book of Revelation (Kitaab-ul-Wahy)",
      "number": 1,
      "hadiths_count": 6
    },
    "hadith_number": 1,
    "grade": "Sahih",
    "narrators": [
      "Abdullah bin Muhammad",
      "Abu Al-Yamaan",
      "Shu'aib",
      "Al-Zuhri"
    ],
    "chain_type": "Muttasil"
  }
}
```
</details>

---

## 🚦 Rate Limiting & High Volume

To ensure stability and high availability for everyone, the public API has a standard rate limit.

> [!IMPORTANT]
> **Public Rate Limit:** 100 requests / minute per IP address.

**Need Enterprise Limits?**
If your application requires extremely high throughput (e.g., 1000+ requests per second), please contact us for a dedicated API key with enterprise routing and customized limits.

- **Contact:** [https://api.kafela.net/contact](https://api.kafela.net/contact) or email [api@kafela.net](mailto:api@kafela.net)

---

## 🤝 Contributing to Documentation

This repository serves as the official documentation and issue tracker for the Kafela API. The core API source code is **closed-source**, but the API endpoints are completely **free and open** for the public to use. 

We welcome community contributions to improve this documentation! If you find a typo or want to add better code examples, feel free to submit a **Pull Request** to this repository. 

For API bug reports or feature requests, please [open an Issue](https://github.com/kafelanetwork/open-hadith-api/issues).

---

## 📄 License

The documentation in this repository is licensed under the [MIT license](LICENSE). The API service itself is proprietary but free to use. The Hadith texts provided through the API may be subject to their own respective public domain licenses.

---

## 📞 Support & Community

<div align="center">

| Platform | Link | Purpose |
| :--- | :--- | :--- |
| 🐛 **Issues** | [Bug Reports & Features](https://github.com/kafelanetwork/open-hadith-api/issues) | Report bugs, request features |
| 📧 **Contact** | [api@kafela.net](mailto:api@kafela.net) | Direct support & enterprise API keys |
| 🌐 **Website** | [kafela.net](https://kafela.net) | Project homepage |
| 🔗 **API Docs** | [api.kafela.net/docs](https://api.kafela.net/docs) | Full interactive documentation |

<br />

<sub>Built with ❤️ by the Kafela Team.</sub><br />
<a href="https://kafela.net">Website</a> • <a href="https://api.kafela.net">API</a> • <a href="https://api.kafela.net/docs">Docs</a> • <a href="https://api.kafela.net/contact">Contact Us</a>

</div>

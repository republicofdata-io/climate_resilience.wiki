## Overview

The User Geolocation Asset is responsible for extracting and geolocating location information from social network user profiles. This is a critical component for analyzing the geographical dimension of climate narratives.

## Process Workflow
### Input Data:
* The asset processes social network conversations and posts from upstream assets:
   - x_conversations
   - x_conversation_posts
* Data is partitioned by a three-hour time window for scalability.

### Location Extraction:
* The author_location field of each user profile is processed using the spaCy Named Entity Recognition (NER) model (en_core_web_sm).
* The model identifies geographic entities labeled as GPE (Geo-Political Entities) from profile descriptions.

### Geocoding:
* Extracted geographic entities are geocoded using the GeoNames API:
   - A search query is sent to GeoNames for each location.
   - The API returns metadata such as country, admin divisions, latitude, and longitude.

### Precision Calculation:
* The latitude and longitude precision are calculated by measuring the number of decimal places in each coordinate.
* Locations are ranked by their total precision score (latitude + longitude), and the most precise entry is selected for each user.

### Deduplication:
* Users are deduplicated based on their social_network_profile_id, retaining only the geolocation with the highest precision.

### Output Data:
* The final geolocation data is returned as a DataFrame, enriched with metadata such as country, admin divisions, and coordinates.

## Known Limitations
Dependency on Profile Data:
* Extracts locations solely from user-provided descriptions, which may be incomplete or missing.

### Geocoding Accuracy:
* Relies on the GeoNames API, which may not always return precise or valid results.

### Rate Limiting:
* The GeoNames API imposes rate limits that can cause delays or failures during high-volume processing.

## Future Improvements
* Explore alternative data sources for location extraction.
* Enhance NLP models for better location identification.
* Integrate fallback mechanisms for geocoding failures.
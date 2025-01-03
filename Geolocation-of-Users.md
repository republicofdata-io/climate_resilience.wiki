### User Geolocation Asset Documentation

#### Overview
The User Geolocation Asset is designed to extract and geolocate location information from social network user profiles. This asset plays a crucial role in analyzing the geographical context of climate narratives.

#### Process Workflow

**Input Data**  
- Processes social network conversations and posts from:
  - `x_conversations`
  - `x_conversation_posts`  
- Data is partitioned into three-hour time windows for efficient processing and scalability.

**Location Extraction**  
- The `author_location` field of each user profile is analyzed using the spaCy Named Entity Recognition (NER) model (`en_core_web_sm`).
- Geographic entities labeled as GPE (Geo-Political Entities) are identified from profile descriptions.

**Geocoding**  
- Identified geographic entities are geocoded using the GeoNames API:
  - Each location is queried in GeoNames.
  - Returns metadata such as country, administrative divisions, latitude, and longitude.

**Fallback to ProxyCurl**  
- If the spaCy extraction yields no precise city-level locations or only one non-city-level location, the ProxyCurl API is used to extract additional location metadata from user profiles.

**Precision Calculation**  
- The precision of latitude and longitude is determined by the number of decimal places in each coordinate.
- Locations are ranked by their total precision score (latitude + longitude). The most precise entry is retained for each user.

**Deduplication**  
- Users are deduplicated based on `social_network_profile_id`, ensuring only the geolocation with the highest precision is retained.

**Output Data**  
- Returns a DataFrame enriched with the following metadata for each user:
  - Country
  - Administrative divisions
  - Coordinates (latitude and longitude)
  - Location description and precision ranking

#### Known Limitations

- **Dependency on Profile Data**:  
  Extracts locations solely from user-provided descriptions, which may be incomplete, ambiguous, or missing.
  
- **Geocoding Accuracy**:  
  The GeoNames API may return imprecise or invalid results for certain queries.
  
- **Rate Limiting**:  
  GeoNames API's rate limits can lead to delays or failures during high-volume processing.

#### Future Improvements

- Enhance the NLP model to improve location identification accuracy.
- Integrate fallback mechanisms for geocoding failures, such as alternative geocoding services.
- Explore supplementary data sources to improve location extraction completeness and reliability.
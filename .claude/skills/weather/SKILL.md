---
name: weather
description: Get current weather and today's forecast for a city. Defaults to Lima, Peru. Use for /weather, "weather", "clima", "what's the weather in X".
argument-hint: "[city]"
---

# Weather

City requested: `$ARGUMENTS`

## Steps

1. Pick the city. If none was given above or in the user's message, use `Lima,Peru`.
2. Sanitize it. Keep only letters, spaces, commas, periods and hyphens. Replace spaces with `+`.
3. Fetch (no API key needed):

   ```bash
   curl -sS --fail --max-time 20 'https://wttr.in/CITY?format=j1'
   ```

4. Check `nearest_area` matches the requested city and country. If not, say which place was returned.
5. Report, concisely:
   - City, country
   - Now: condition, `temp_C`, `FeelsLikeC`, `humidity`, `windspeedKmph`, `uvIndex`
   - Today: `weather[0].mintempC` / `maxtempC`, highest `chanceofrain` in `weather[0].hourly`

If the request fails, show the error. Never invent weather data.

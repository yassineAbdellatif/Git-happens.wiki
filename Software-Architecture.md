(to do: Design Patterns: Document the patterns used (e.g., Singleton, Observer) and how they evolved.)

# Diagrams

## Basic Domain Model

<img width="558" height="900" alt="SOEN 390 Domain Model" src="https://github.com/user-attachments/assets/c28ae3fb-e654-4272-b725-5b20d5494eea" />


## Component Diagram

<img width="773" height="575" alt="Campus Navigation System" src="https://github.com/user-attachments/assets/59b25094-12b4-4a4d-8742-840477384ca4" />

## Class Diagram

<img width="670" height="752" alt="Screenshot 2026-02-01 at 6 10 11 PM" src="https://github.com/user-attachments/assets/70152793-7395-4795-9d7e-ae6704ce6bf6" />


# Libraries Analysis 
For each category, we investigated multiple alternatives and selected the most appropriate stack based on ease of integration, cost-efficiency, and project requirements.

## Mapping & Navigation: Mappedin vs. Google Maps vs. Mapbox
| **Library** | **Pros** | **Cons** | **Decision**|
|-------------|----------|----------|-------------|
|**Mappedin**|Native indoor routing/POI support; accessibility-friendly paths| Limited logic customization; cost for advanced features| Indoor Mapping|
|**Google Maps**|Industry-standard; high quality real-time transit/outdoor data|Cost for heavy API usage; doesn't support indoor mapping|Outdoor Mapping|
|**Mapbox**|Highly customizable map styling|**Rejected**: Google Maps provides more reliable routing and transit support for our use case.|Rejected|
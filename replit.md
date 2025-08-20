# Heritage Bengal - West Bengal Cultural Tourism Platform

## Overview

Heritage Bengal is a comprehensive cultural tourism web application that showcases West Bengal's rich heritage through interactive experiences. The platform serves as a digital gateway for travelers to explore heritage destinations, festivals, cultural experiences, local guides, and authentic Bengali cuisine. It combines modern web technologies with traditional Bengali aesthetic elements to create an immersive cultural discovery platform.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Technology Stack**: Pure HTML5, CSS3, and vanilla JavaScript for maximum compatibility and performance
- **Design System**: Custom CSS framework featuring Bengali-inspired color palette (saffron, terracotta, gold, green, red) and cultural patterns
- **Typography**: Multi-font system combining Inter (modern), Playfair Display (elegant headings), Kalam (Bengali script), and Crimson Text (traditional serif)
- **Layout Structure**: Responsive grid-based layouts with mobile-first approach and sticky navigation
- **Component System**: Modular JavaScript classes for different features (TripPlanner, FoodGuide, HeritageMap, HeritageChatbot)

### Navigation & User Experience
- **Multi-page Architecture**: Dedicated pages for destinations, festivals, experiences, guides, food guide, and trip planner
- **Interactive Elements**: Drag-and-drop trip planning, heritage map exploration, and AI chatbot assistance
- **Cultural Integration**: Bengali text alongside English, traditional pattern overlays, and heritage-themed visual elements
- **Accessibility**: Semantic HTML structure, proper heading hierarchy, and keyboard navigation support

### Data Management
- **Static Data Architecture**: JSON-based data storage for destinations, festivals, experiences, guides, and food items
- **Content Categories**: Organized data structure covering heritage sites, cultural events, workshops, local expertise, and culinary experiences
- **Template System**: Pre-built itinerary templates for different travel styles (heritage, cultural immersion, food tours)
- **Filtering & Search**: Client-side filtering capabilities for all content types with category-based organization

### Interactive Features
- **AI Travel Assistant**: Intelligent chatbot with pattern-matching responses, voice input support, and contextual suggestions
- **Trip Planner**: Visual drag-and-drop interface for creating custom itineraries with cost calculations and day-by-day planning
- **Heritage Map**: Interactive map of West Bengal with plotted heritage sites and detailed location information
- **Cultural Experiences**: Workshop booking system with instructor profiles and skill-level categorization

### Content Management
- **Heritage Destinations**: Categorized by type (palace, temple, fort) with UNESCO status, visiting hours, and historical significance
- **Festival Calendar**: Seasonal events with cultural significance, ritual descriptions, and best viewing locations
- **Food Guide**: Comprehensive Bengali cuisine database with recipes, restaurant recommendations, and cultural context
- **Local Guides**: Profile system with ratings, specialties, availability status, and contact information

### Performance & Optimization
- **Static Asset Delivery**: Optimized image loading with placeholder system and lazy loading implementation
- **Modular JavaScript**: Component-based architecture allowing selective loading of features
- **CSS Optimization**: Custom utility classes and component-specific stylesheets for efficient styling
- **Mobile Performance**: Lightweight vanilla JavaScript implementation ensuring fast mobile performance

## External Dependencies

### Content Delivery
- **Google Fonts**: Typography system using Inter, Playfair Display, Kalam, and Crimson Text font families
- **Font Awesome**: Icon library (v6.0.0) for consistent iconography throughout the platform
- **Image Placeholders**: Placeholder system for heritage sites, festivals, food items, and guide profiles pending actual content

### Browser APIs
- **Speech Recognition**: Web Speech API integration for voice-enabled chatbot interactions
- **Local Storage**: Browser storage for chat history, user preferences, and trip planning data
- **Geolocation**: Location services for proximity-based heritage site recommendations

### Development Tools
- **PostCSS**: CSS processing with autoprefixer for cross-browser compatibility
- **Static Hosting**: Platform designed for static hosting environments with no backend dependencies

### Future Integration Readiness
- **Database Migration Path**: JSON data structure designed for easy migration to PostgreSQL with Drizzle ORM
- **API Compatibility**: Frontend architecture prepared for RESTful API integration when backend is implemented
- **User Authentication**: Frontend structure ready for session management and user account features
# Shaadify - Wedding Budget Visualizer (Pakistan Edition)

An interactive, highly visual mobile/web application that helps Pakistani families plan weddings through a drag-and-drop interface. Instead of traditional calculators, the app acts like a digital wedding moodboard + budgeting engine + vendor marketplace.

## Features

### 🖼️ Core Features

- **Drag & Drop Wedding Canvas** - Build your event by dragging items like venue, décor, catering, photographer, etc.
- **Dynamic Budget Meter** - Real-time visual meter showing budget status (Green → Yellow → Red)
- **AI Moodboard Generator** - AI creates visuals based on theme, event type, and color palette
- **AI Bride Personality Matcher** - Answer questions to get personalized theme and vendor recommendations
- **Outfit-to-Theme AI Matching** - Upload bridal dress to get matching décor suggestions
- **Price Simulator** - "What If?" scenarios to see budget impact of changes
- **Vendor Marketplace** - Browse and filter vendors by category and city
- **Auto-Pricing Cards** - See price ranges for each item
- **Wedding Timeline Auto-Generator** - Automatically generates timeline based on selected items
- **Multi-Event Planner** - Plan Mehndi, Barat, Walima, Mayun, and Engagement separately

## Tech Stack

- **Framework**: Flutter (Android + iOS + Web)
- **State Management**: Provider
- **Backend**: Ready for Node.js/Express.js + Supabase/Firebase integration
- **AI**: Mock AI services (ready for OpenAI/Stable Diffusion integration)

## Getting Started

### Prerequisites

- Flutter SDK (3.10.3 or higher)
- Dart SDK
- Android Studio / Xcode (for mobile development)
- VS Code / Android Studio (recommended IDE)

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd shaadify
```

2. Install dependencies:
```bash
flutter pub get
```

3. Run the app:
```bash
flutter run
```

## Project Structure

```
lib/
├── constants/          # App constants and configurations
├── models/            # Data models (WeddingItem, Vendor, Event, etc.)
├── providers/         # State management (WeddingProvider)
├── screens/           # App screens
│   ├── home_screen.dart
│   ├── event_selection_screen.dart
│   ├── drag_drop_canvas_screen.dart
│   ├── vendor_marketplace_screen.dart
│   ├── moodboard_screen.dart
│   ├── personality_quiz_screen.dart
│   ├── timeline_screen.dart
│   └── price_simulator_screen.dart
├── services/          # Business logic services
│   ├── wedding_service.dart
│   ├── ai_service.dart
│   └── quiz_service.dart
├── utils/             # Utility functions
│   ├── price_formatter.dart
│   └── budget_indicator.dart
├── widgets/           # Reusable widgets
│   ├── budget_meter.dart
│   ├── draggable_item_card.dart
│   └── selected_item_card.dart
└── main.dart          # App entry point
```

## Key Features Implementation

### Drag & Drop Canvas
The core feature allows users to drag wedding items from a sidebar onto a canvas. Each item shows price ranges and updates the budget meter in real-time.

### Budget Meter
Visual indicator that changes color based on budget status:
- **Green**: Within budget (< 80% of budget)
- **Yellow**: Moderate (80-100% of budget)
- **Red**: Over budget (> 100% of budget)

### AI Services
Currently uses mock AI services. Ready for integration with:
- OpenAI Images API for moodboard generation
- Stable Diffusion for custom image generation
- Custom ML models for color palette extraction

### Vendor Marketplace
Browse vendors by category and city. Each vendor shows:
- Rating and reviews
- Package options
- Contact information
- Booking options

## Event Types Supported

1. **Mehndi** - Traditional henna ceremony
2. **Barat** - Main wedding ceremony
3. **Walima** - Reception dinner
4. **Mayun** - Pre-wedding celebration
5. **Engagement** - Engagement ceremony

## Wedding Themes

- Royal
- Pastel
- Neon
- Rustic
- Garden
- Classic Red
- Modern Minimalist
- Vintage
- Boho
- Luxury

## Pakistani Cities Supported

Karachi, Lahore, Islamabad, Rawalpindi, Faisalabad, Multan, Peshawar, Quetta, Sialkot, Gujranwala, Hyderabad, Sargodha

## Future Enhancements

- [ ] Backend API integration
- [ ] Real AI image generation
- [ ] User authentication
- [ ] Save/load wedding plans
- [ ] PDF export functionality
- [ ] Vendor booking system
- [ ] Payment integration
- [ ] Push notifications
- [ ] Social sharing

## Contributing

This is a university project. Contributions are welcome!

## License

This project is for educational purposes.

## Contact

For questions or support, please contact the development team.

---

**Note**: This app is specifically tailored for Pakistan's wedding industry, with real Pakistani pricing, themes, and vendor models.

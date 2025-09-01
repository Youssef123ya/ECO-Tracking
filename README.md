# Waste Classification Application

A comprehensive waste classification system built with Azure services, React frontend, and AI-powered image recognition.

## 🌍 Project Overview

This application helps users classify waste materials using AI image recognition, track recycling habits, and find nearby recycling centers. Built with modern web technologies and Azure cloud services.

## 📊 Dataset Information

- **Source**: Kaggle - phenomsg/waste-classification
- **Total Images**: 2,939
- **Total Size**: 1.04 GB
- **Categories**: 4 main categories, 18 subcategories
  - **Hazardous**: Batteries, E-Waste, Paints, Pesticides (950 images)
  - **Non-Recyclable**: Ceramic, Diapers, Plastic Bags, Sanitary, Styrofoam (647 images)
  - **Organic**: Coffee/Tea Bags, Egg Shells, Food Scraps, Kitchen Waste, Yard Trimmings (677 images)
  - **Recyclable**: Cans, Glass, Paper, Plastic Bottles (665 images)

## 🏗️ Architecture

### Backend (Azure)
- **Azure App Service**: Web API hosting
- **Azure Functions**: Serverless API endpoints
- **Azure Cosmos DB**: User data and recycling logs
- **Azure AD B2C**: User authentication
- **Azure Custom Vision**: AI image classification
- **Azure Blob Storage**: Image storage

### Frontend (React/Next.js)
- **Next.js**: React framework with SSR
- **Mantine UI**: Component library
- **TypeScript**: Type safety
- **React Query**: Data fetching and caching
- **Mapbox**: Interactive maps for recycling centers

### AI/ML
- **Azure Custom Vision**: Pre-trained waste classification
- **Computer Vision API**: Image processing
- **Custom ML Models**: Enhanced classification accuracy

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- Azure CLI
- Azure Subscription
- Git

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Youssef123ya/ECO-Tracking.git
   cd ECO-Tracking
   ```

2. **Backend Setup**
   ```bash
   cd backend
   npm install
   cp .env.example .env
   # Configure Azure resources (see backend/README.md)
   npm run dev
   ```

3. **Frontend Setup**
   ```bash
   cd frontend
   npm install
   npm run dev
   ```

## 📁 Project Structure

```
├── backend/                 # Azure backend services
│   ├── api/                # API endpoints
│   ├── models/             # Data models
│   ├── config/             # Configuration files
│   └── utils/              # Utility functions
├── frontend/               # React frontend
│   ├── src/
│   │   ├── components/     # React components
│   │   ├── pages/          # Next.js pages
│   │   ├── hooks/          # Custom React hooks
│   │   ├── utils/          # Utility functions
│   │   └── types/          # TypeScript types
│   └── public/             # Static assets
├── ai-model/               # AI/ML components
│   ├── training/           # Model training scripts
│   ├── data/               # Dataset management
│   └── scripts/            # Utility scripts
├── docs/                   # Documentation
└── tests/                  # Test suites
```

## 🔧 Features

### Core Features
- ✅ Waste image classification
- ✅ User authentication
- ✅ Recycling habit tracking
- 🔄 Interactive recycling center map
- 🔄 Personal statistics dashboard
- ⏳ Gamification and rewards
- ⏳ Educational content

### API Endpoints
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `POST /api/recycling/classify` - Classify waste image
- `POST /api/recycling/log` - Log recycling entry
- `GET /api/recycling/history/{userId}` - Get user's recycling history
- `GET /api/recycling-centers` - Get nearby recycling centers

## 🛠️ Development

### Backend Development
```bash
cd backend
npm run dev          # Start development server
npm run build        # Build for production
npm run test         # Run tests
```

### Frontend Development
```bash
cd frontend
npm run dev          # Start development server
npm run build        # Build for production
npm run test         # Run tests
npm run lint         # Run ESLint
```

## 🌐 Live Demo

- **Backend API**: Running with comprehensive endpoints for authentication, classification, and data management
- **Frontend UI**: Modern React interface with Mantine components
- **Features**: Image classification, user management, recycling tracking

## 🔐 Environment Variables

### Backend (.env)
```
NODE_ENV=development
PORT=3001
JWT_SECRET=your_jwt_secret
COSMOS_DB_ENDPOINT=your_cosmos_endpoint
CUSTOM_VISION_ENDPOINT=your_cv_endpoint
```

### Frontend (.env.local)
```
NEXT_PUBLIC_API_BASE_URL=your_api_url
NEXT_PUBLIC_MAPBOX_TOKEN=your_mapbox_token
```

## 📚 Documentation

- [Backend API Documentation](./docs/api.md)
- [Frontend Component Guide](./docs/frontend.md)
- [AI Model Training Guide](./docs/ai-model.md)
- [Azure Deployment Guide](./docs/deployment.md)

## 🧪 Testing

```bash
# Run all tests
npm run test:all

# Backend tests
cd backend && npm test

# Frontend tests
cd frontend && npm test
```

## 📈 Performance Metrics

- **Model Accuracy**: Target 90%+ classification accuracy
- **API Response Time**: <200ms average
- **Frontend Load Time**: <3s initial load
- **Image Processing**: <5s for classification

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👥 Team

- **Backend Developer**: Azure services and API development
- **Frontend Developer**: React/Next.js interface
- **AI/Data Specialist**: Machine learning and data processing

---

Built with ♻️ for a sustainable future
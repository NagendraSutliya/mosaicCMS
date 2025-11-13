# MosaicCMS

A modern, headless Content Management System built with React, Node.js, GraphQL, and MongoDB. MosaicCMS provides a flexible, developer-friendly platform for managing content with a beautiful, intuitive interface.

## 🚀 Features

- **Headless Architecture**: API-first design for maximum flexibility
- **Dynamic Content Models**: Create custom content types with flexible field configurations
- **GraphQL API**: Modern, efficient data fetching with strong typing
- **Real-time Updates**: Live content management with instant feedback
- **Authentication & Authorization**: Secure user management with JWT tokens
- **Responsive Design**: Beautiful UI that works on all devices
- **TypeScript**: Full type safety across the entire stack

## 🏗️ Tech Stack

### Frontend (Client)
- **React 18** with TypeScript
- **Vite** for fast development and building
- **Tailwind CSS** for styling
- **Apollo Client** for GraphQL integration
- **React Router** for navigation
- **Heroicons** for beautiful icons

### Backend (Server)
- **Node.js** with TypeScript
- **Express.js** web framework
- **Apollo Server** for GraphQL API
- **MongoDB** with Mongoose ODM
- **JWT** for authentication
- **Passport.js** for OAuth integration

## 📁 Project Structure

```
MosaicCMS/
├── client/                 # React frontend application
│   ├── src/
│   │   ├── components/     # Reusable UI components
│   │   ├── pages/          # Page components
│   │   ├── context/        # React context providers
│   │   ├── hooks/          # Custom React hooks
│   │   ├── graphql/        # GraphQL queries and mutations
│   │   └── types/          # TypeScript type definitions
│   └── public/             # Static assets
├── server/                 # Node.js backend application
│   ├── models/             # MongoDB data models
│   ├── schema/             # GraphQL schema and resolvers
│   ├── middleware/         # Express middleware
│   └── utils.ts            # Utility functions
└── firebase.json           # Firebase deployment config
```

## 🚦 Getting Started

### Prerequisites

- Node.js 20.x or higher
- MongoDB (local or cloud instance)
- Yarn package manager

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd MosaicCMS
```

2. Install dependencies for all workspaces:
```bash
yarn install
```

3. Set up environment variables:
```bash
# Copy example environment files
cp server/.env.example server/.env
cp client/.env.example client/.env
```

4. Configure your environment variables in `server/.env`:
```env
MONGODB_URI=mongodb://localhost:27017/mosaiccms
JWT_SECRET=your-secret-key
PORT=4000
```

### Development

Run both client and server in development mode:
```bash
yarn dev
```

Or run them separately:
```bash
# Frontend only
yarn dev:client

# Backend only
yarn dev:server
```

The application will be available at:
- Frontend: http://localhost:5173
- Backend GraphQL: http://localhost:4000/graphql

### Building for Production

Build both client and server:
```bash
yarn build
```

Start the production server:
```bash
yarn start
```

## 📚 Key Concepts

### Content Models
Define the structure of your content by creating custom content models with various field types:
- Text (short and long)
- Number
- Boolean
- Date
- Media (images, files)
- Reference (relationships between content)
- JSON (structured data)

### Content Entries
Create actual content instances based on your content models. Each entry can have different statuses (draft, published, archived).

### GraphQL API
Access your content through a powerful GraphQL API that provides:
- Type-safe queries and mutations
- Real-time subscriptions
- Efficient data fetching
- Strong schema validation

## 🔧 Available Scripts

| Command | Description |
|---------|-------------|
| `yarn dev` | Run both client and server in development mode |
| `yarn dev:client` | Run only the frontend in development mode |
| `yarn dev:server` | Run only the backend in development mode |
| `yarn build` | Build both client and server for production |
| `yarn build:client` | Build only the frontend |
| `yarn build:server` | Build only the backend |
| `yarn start` | Start the production server |

## 🌐 Deployment

### Firebase Hosting (Frontend)
The project is configured for Firebase Hosting deployment with `firebase.json`.

### Production Environment
1. Build the project: `yarn build`
2. Deploy the server to your preferred hosting platform
3. Deploy the client build to your CDN/hosting service
4. Update environment variables for production

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/new-feature`
3. Commit your changes: `git commit -am 'Add new feature'`
4. Push to the branch: `git push origin feature/new-feature`
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🆘 Support

If you encounter any issues or have questions:
1. Check the [documentation](./docs)
2. Search existing [issues](./issues)
3. Create a new issue with detailed information

## 🗺️ Roadmap

- [ ] Multi-language support
- [ ] Advanced media management
- [ ] Workflow and approval processes
- [ ] Plugin system
- [ ] Advanced caching strategies
- [ ] Real-time collaboration features

---

Built with ❤️ using modern web technologies
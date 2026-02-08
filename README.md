# GeoLocator App - Full-Stack Geolocation Lookup

A full-stack web application for geocoding addresses and retrieving location details, built to learn full-stack development fundamentals with Next.js, Express, and MongoDB.

> **Learning Project:** Built to understand full-stack architecture, API integration, database design, and deployment workflows. This project represents an important step in my development journey toward building production-grade applications like SERC and Marn Payload.

🔗 **Live Demo:** [GeoLocator Backend on Render](https://geolocatorbackend.onrender.com)

---

## 📋 Overview

GeoLocator is a straightforward web application that accepts an address as input and returns detailed location information including coordinates, city, state, country, and an interactive map. The project was built to gain hands-on experience with full-stack development concepts before tackling more complex client projects.

### Learning Objectives Achieved

✅ **Full-Stack Architecture:** Frontend (Next.js) + Backend (Express) + Database (MongoDB)  
✅ **RESTful API Design:** Built custom API endpoints with proper HTTP methods  
✅ **External API Integration:** Geoapify Geocoding API  
✅ **Database Operations:** MongoDB with Mongoose ODM  
✅ **Email Functionality:** Nodemailer for sending results  
✅ **Form Handling:** React Hook Form with validation  
✅ **Deployment:** Frontend (Vercel) + Backend (Render)  
✅ **Environment Variables:** Secure API key management  
✅ **Error Handling:** Basic error handling patterns

---

## ✨ Features

### Core Functionality

- **Address Geocoding:** Convert any address to precise coordinates
- **Location Details:** Extract name, street, suburb, city, state, country
- **Visual Map:** Display location on interactive map via Geoapify
- **Email Results:** Send location details to user's email
- **Result Caching:** Store previous searches in MongoDB for faster retrieval

### Technical Features

- **Form Validation:** React Hook Form with required field validation
- **Loading States:** Visual feedback during API calls
- **Responsive Design:** Tailwind CSS with mobile-first approach
- **Component Library:** NextUI for consistent UI components
- **Conditional Rendering:** Display results only after successful query

---

## 🛠️ Tech Stack

### Frontend

- **Next.js 14** - React framework with App Router
- **React 18** - UI library
- **NextUI** - React component library
- **Tailwind CSS** - Utility-first styling
- **React Hook Form** - Form validation
- **Framer Motion** - Animation library
- **Axios** - HTTP client

### Backend

- **Express.js** - Node.js web framework
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB ODM
- **Nodemailer** - Email sending
- **Geoapify API** - Geocoding service
- **Google Maps Services** - Additional mapping functionality
- **dotenv** - Environment variable management
- **CORS** - Cross-origin resource sharing

---

## 📁 Project Structure

```
geoLocatorApp/
├── Frontend/
│   ├── src/
│   │   └── app/
│   │       ├── page.js          # Main application page
│   │       ├── layout.js        # Root layout
│   │       ├── providers.js     # NextUI provider setup
│   │       ├── globals.css      # Global styles
│   │       └── favicon.ico
│   │
│   ├── public/                  # Static assets
│   ├── next.config.js
│   ├── tailwind.config.js
│   └── package.json
│
├── Backend/
│   ├── controllers/
│   │   └── geoLocationController.js  # Business logic
│   │
│   ├── models/
│   │   └── GeoLocationModel.js       # MongoDB schema
│   │
│   ├── routes/
│   │   └── geolocator.js             # API routes
│   │
│   ├── server.js                # Express server setup
│   └── package.json
│
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- Node.js 16.0 or higher
- MongoDB instance (local or cloud)
- Geoapify API key ([Get one free](https://www.geoapify.com/))
- SMTP credentials for email (optional)

### Installation

1. **Clone the repository**

```bash
git clone https://github.com/yourusername/geoLocatorApp
cd geoLocatorApp
```

2. **Backend Setup**

```bash
cd Backend
npm install
```

Create `.env` file:

```env
PORT=4000
MONGO_URI=mongodb://localhost:27017/geolocator
GEOAPIFY_API_KEY=your-geoapify-api-key

# Email configuration (optional)
NODEMAILER_SMTP=smtp.gmail.com
NODEMAILER_PORT=465
NODEMAILER_USER=your-email@gmail.com
NODEMAILER_PASS=your-app-password
```

Start backend:

```bash
npm run dev
```

3. **Frontend Setup**

```bash
cd ../Frontend
npm install
```

Create `.env.local`:

```env
NEXT_PUBLIC_API_URL=http://localhost:4000
```

Start frontend:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

---

## 🎨 Key Implementations

### 1. Address Geocoding with Caching

The backend checks MongoDB before making external API calls to improve performance:

```javascript
// controllers/geoLocationController.js

const getLocationByAddress = async (req, res) => {
  const address = req.params.address;

  // Check if we've already geocoded this address
  const dbLocation = await Geolocation.findOne({
    query: { text: address },
  });

  if (!dbLocation) {
    // Make API call to Geoapify
    const config = {
      method: "get",
      url: `https://api.geoapify.com/v1/geocode/search?text=${address}&apiKey=${process.env.GEOAPIFY_API_KEY}`,
    };

    const response = await axios(config);

    // Save to database for future queries
    const location = new Geolocation({
      query: { text: address },
      location: response.data.features[0].properties,
    });

    await location.save();
    res.status(200).json(location);
  } else {
    // Return cached result
    res.status(200).json(dbLocation);
  }
};
```

**Learning Points:**

- Caching strategy reduces API costs
- Mongoose queries with `findOne`
- Async/await pattern
- Error handling with try/catch

### 2. MongoDB Schema Design

Structured schema for location data:

```javascript
// models/GeoLocationModel.js

const geolocationSchema = new Schema(
  {
    location: {
      name: String,
      housenumber: String,
      street: String,
      suburb: String,
      city: String,
      state: String,
      country: { type: String, required: true },
      lon: { type: Number, required: true },
      lat: { type: Number, required: true },
      result_type: { type: String, required: true },
    },
    query: {
      text: { type: String, required: true },
    },
  },
  { timestamps: true },
);
```

**Learning Points:**

- Schema design with nested objects
- Required vs optional fields
- Timestamps for tracking
- Data validation at model level

### 3. Form Handling with React Hook Form

Clean form validation on the frontend:

```javascript
// Frontend/src/app/page.js

const {
  register,
  handleSubmit,
  formState: { errors },
} = useForm();

const onSubmit = async (data) => {
  const config = {
    method: "post",
    url: `${process.env.NEXT_PUBLIC_API_URL}/api/geolocator/location/${data.address}`,
  };

  const response = await axios(config);
  setLocation(response.data.location);
};

return (
  <form onSubmit={handleSubmit(onSubmit)}>
    <Input
      {...register("address", { required: true })}
      type="text"
      label="Address"
      placeholder="United Arab Emirates"
    />
    {errors.address && <span>This field is required</span>}
    <Button type="submit" color="primary">
      Submit
    </Button>
  </form>
);
```

**Learning Points:**

- React Hook Form integration
- Form validation
- Error display
- Submit handling

### 4. Email Functionality

Send location results via email using Nodemailer:

```javascript
// controllers/geoLocationController.js

const sendEmailWithLocationDetails = async (req, res) => {
  const { email, id } = req.query;

  const data = await Geolocation.findById(id);

  const transporter = nodemailer.createTransport({
    host: process.env.NODEMAILER_SMTP,
    port: process.env.NODEMAILER_PORT,
    secure: true,
    auth: {
      user: process.env.NODEMAILER_USER,
      pass: process.env.NODEMAILER_PASS,
    },
  });

  const location = data.location;
  const info = await transporter.sendMail({
    from: process.env.NODEMAILER_USER,
    to: email,
    subject: "Your Location Details",
    html: `
      <h2>Location Information</h2>
      <p><strong>Address:</strong> ${location.name}</p>
      <p><strong>City:</strong> ${location.city}</p>
      <p><strong>Country:</strong> ${location.country}</p>
      <p><strong>Coordinates:</strong> ${location.lat}, ${location.lon}</p>
    `,
  });

  res.status(200).json({ message: "Email sent successfully" });
};
```

**Learning Points:**

- SMTP configuration
- Email HTML templates
- Async email sending
- Environment variable security

### 5. Static Map Display

Display location on map using Geoapify Static Maps:

```javascript
// Frontend/src/app/page.js

{
  location && (
    <img
      width="600"
      height="400"
      src={`https://maps.geoapify.com/v1/staticmap?style=osm-carto&width=600&height=400&center=lonlat:${location.lon},${location.lat}&zoom=14&scaleFactor=2&apiKey=${process.env.NEXT_PUBLIC_GEOAPIFY_KEY}`}
      alt={location.name}
    />
  );
}
```

**Learning Points:**

- Static map API usage
- Dynamic URL construction
- Conditional rendering
- Image optimization

---

## 🌐 API Endpoints

### GET /api/geolocator

Get all saved locations

```javascript
Response: [
  {
    _id: "...",
    location: { name, city, country, lat, lon, ... },
    query: { text: "search query" },
    createdAt: "...",
    updatedAt: "..."
  }
]
```

### POST /api/geolocator/location/:address

Geocode an address

```javascript
Request: POST /api/geolocator/location/Dubai
Response: {
  _id: "...",
  location: {
    name: "Dubai",
    city: "Dubai",
    country: "United Arab Emirates",
    lat: 25.2048,
    lon: 55.2708,
    result_type: "city",
    ...
  },
  query: { text: "Dubai" }
}
```

### POST /api/geolocator/sendEmail

Email location details

```javascript
Request: POST /api/geolocator/sendEmail?id=<location_id>&email=user@example.com
Response: { message: "Email sent successfully" }
```

---

## 📦 Deployment

### Backend (Render)

1. Create new Web Service on Render
2. Connect GitHub repository
3. Set build command: `cd Backend && npm install`
4. Set start command: `node Backend/server.js`
5. Add environment variables:
   - `MONGO_URI`
   - `GEOAPIFY_API_KEY`
   - `NODEMAILER_*` (if using email)

### Frontend (Vercel)

1. Import repository to Vercel
2. Set root directory: `Frontend`
3. Framework preset: Next.js
4. Add environment variable:
   - `NEXT_PUBLIC_API_URL=https://your-backend.onrender.com`

---

## 🎓 What I Learned

### Technical Skills

This project taught me fundamental concepts that I later applied in production projects:

**Full-Stack Development:**

- Connecting frontend to backend API
- CORS configuration and cross-origin requests
- Environment variable management
- Deployment of separate frontend/backend

**Database Operations:**

- MongoDB connection and configuration
- Mongoose schema design
- CRUD operations
- Query optimization with caching

**API Integration:**

- Working with external APIs (Geoapify)
- API key management
- Error handling for API failures
- Rate limiting considerations

**Form Handling:**

- React Hook Form setup
- Validation patterns
- Error display
- Submit handlers

**Email Systems:**

- SMTP configuration
- HTML email templates
- Async email sending
- Error handling

### Professional Skills

**Problem Solving:**

- Implemented caching to reduce API costs
- Designed clean database schema
- Handled edge cases in geocoding

**Code Organization:**

- MVC pattern in Express
- Component structure in React
- Separation of concerns
- Environment configuration

**Deployment:**

- Deployed to production (Render + Vercel)
- Managed environment variables
- Monitored application performance
- Debugged production issues

---

## 🔮 Project Evolution & Growth

### This Project Led To:

This simple application was the foundation for more complex work:

**Direct Applications:**

1. **SERC Website** - Applied Next.js knowledge at scale
2. **Madeira (Afaq Global)** - Used MongoDB + API integration patterns
3. **Marn Payload CMS** - Extended full-stack architecture concepts

**Skills Gained:**

- Full-stack thinking (frontend + backend + database)
- API design patterns
- Database schema design
- Deployment workflows
- Production debugging

**What I Would Do Differently Now:**

- Add authentication for saved searches
- Implement proper error boundaries
- Add loading states and optimistic UI
- Use React Query for caching
- Add comprehensive testing
- Implement rate limiting
- Better TypeScript integration
- Add user dashboard for history

---

## 🐛 Known Limitations & Learning Opportunities

### Current Limitations

**Security:**

- API keys should be managed server-side only
- No rate limiting on endpoints
- CORS policy could be more restrictive

**User Experience:**

- No loading indicators during API calls
- Limited error feedback
- No input sanitization
- No autocomplete for addresses

**Architecture:**

- No authentication system
- No user-specific data storage
- Limited error handling
- No request logging

**Code Quality:**

- Some commented-out code remains
- Could benefit from TypeScript
- Missing comprehensive error handling
- Limited input validation

### Why These Exist

These limitations reflect the learning nature of the project. Each issue taught me something:

- Security practices → Applied in SERC
- UX patterns → Improved in Marn Payload
- Architecture decisions → Refined in Madeira
- Code quality → Enhanced in all subsequent projects

---

## 💡 Lessons Applied to Later Projects

### Pattern Recognition

**From GeoLocator → To Production Projects:**

1. **Caching Strategy**
   - GeoLocator: Simple MongoDB cache
   - SERC: ISR with 10-second revalidation
   - Madeira: Strapi caching layer

2. **Form Handling**
   - GeoLocator: Basic React Hook Form
   - Marn Payload: Complex multi-step forms
   - SERC: Advanced validation patterns

3. **API Integration**
   - GeoLocator: Single external API
   - Madeira: Complex Strapi CMS integration
   - Marn Payload: Multiple API endpoints with filters

4. **Database Design**
   - GeoLocator: Basic Mongoose schema
   - Madeira: Relational data with Strapi
   - Marn Payload: PostgreSQL with Drizzle ORM

---

## 👤 Author

**Ayham Mesho**  
Full-Stack Developer

- **Portfolio:** [ayhammesho.com](https://www.ayhammesho.com)
- **LinkedIn:** [linkedin.com/in/ayhammesho](https://www.linkedin.com/in/ayhammesho/)
- **GitHub:** [github.com/yourusername](https://github.com/yourusername)
- **Email:** ayham.mesho.dev@gmail.com

---

## 🙏 Acknowledgments

- **Geoapify** - For the geocoding API and static maps
- **Next.js Team** - For excellent documentation
- **Vercel & Render** - For free hosting

---

## 📄 Project Context

**Type:** Learning Project  
**Timeline:** Built as part of full-stack learning journey  
**Purpose:** Understand fundamentals before tackling client projects

**What This Project Is:**

- A working full-stack application
- Hands-on learning with real deployment
- Foundation for more complex projects
- Part of my development journey

**What This Project Isn't:**

- A production-grade enterprise application
- Feature-complete commercial software
- Representative of current skill level (see SERC, Marn, Madeira for that)

---

## 🌟 Growth Journey

This project represents an important milestone in my development as a software engineer:

**Where I Started:**

- Learning full-stack concepts
- Understanding API integration
- Practicing deployment workflows

**Where It Led:**

- **SERC** (Next.js + TypeScript) - Bilingual production site, 10K+ users
- **Marn Payload CMS** (Next.js 15 + Payload) - Enterprise CMS, 50+ variants
- **Madeira** (Next.js + Strapi) - Full-stack corporate site, 70+ components

**Why I'm Sharing It:**

- Embracing the learning process
- Showing growth trajectory
- Demonstrating work ethic
- Being authentic about my journey

Every developer has simple projects in their past. The difference is whether you hide them or embrace them as part of your growth.

---

**Built With:** Next.js 14, Express, MongoDB, Geoapify, Nodemailer

**Deployed:** [Backend on Render](https://geolocatorbackend.onrender.com) | Frontend on Vercel

**Note:** This is a learning project built to understand full-stack fundamentals. It represents an important step in my journey toward building production applications like SERC, Marn Payload, and Madeira. I share it as part of my authentic developer story - acknowledging where I started and celebrating how far I've come.

---

> "The expert in anything was once a beginner." - Helen Hayes

This project was that beginning. The production projects that followed are the result.

# ===== WANGZISHIELD COMPLETE PROJECT =====
# Copy-paste this into a file and run it

#!/bin/bash

# Create directory structure
mkdir -p WangziShield/{frontend/{css,js},backend/{models,routes,middleware},.github/workflows}
cd WangziShield

# ===== BACKEND FILES =====

# 1. backend/package.json
cat > backend/package.json << 'EOF'
{"name":"wangzishield-backend","version":"1.0.0","description":"WangziShield AI Backend","main":"server.js","scripts":{"start":"node server.js","dev":"nodemon server.js","test":"jest"},"dependencies":{"bcrypt":"^5.1.1","cors":"^2.8.5","dotenv":"^16.4.5","express":"^4.19.2","express-ratelimit":"^7.1.5","jsonwebtoken":"^9.0.2","mongoose":"^7.0.0","multer":"^1.4.5-lts.1"},"devDependencies":{"nodemon":"^3.0.1","jest":"^29.5.0","supertest":"^6.3.3"}}
EOF

# 2. backend/.env.example
cat > backend/.env.example << 'EOF'
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/wangzishield
JWT_SECRET=your_jwt_secret_key_change_this
JWT_EXPIRE=2h
NODE_ENV=development
EOF

# 3. backend/server.js
cat > backend/server.js << 'EOF'
const express=require('express');const cors=require('cors');const dotenv=require('dotenv');const mongoose=require('mongoose');const rateLimit=require('express-ratelimit');dotenv.config();const app=express();const PORT=process.env.PORT||5000;app.use(cors());app.use(express.json({limit:'50mb'}));app.use(express.urlencoded({limit:'50mb',extended:true}));const limiter=rateLimit({windowMs:15*60*1000,max:100});app.use(limiter);mongoose.connect(process.env.MONGODB_URI||'mongodb://127.0.0.1:27017/wangzishield').then(()=>console.log('✅ MongoDB Connected')).catch(err=>{console.error('❌ MongoDB Connection Failed:',err);process.exit(1)});app.use('/api',require('./routes/auth'));app.use('/api',require('./routes/documents'));app.use('/api',require('./routes/admin'));app.use('/api',require('./routes/logs'));app.get('/health',(req,res)=>{res.json({status:'OK',timestamp:new Date()})});app.use((req,res)=>{res.status(404).json({success:false,message:'Endpoint not found'})});app.use((err,req,res,next)=>{console.error(err);res.status(err.status||500).json({success:false,message:err.message||'Internal server error'})});app.listen(PORT,()=>{console.log(`🚀 WangziShield Server running on port ${PORT}`);console.log(`📧 API: http://localhost:${PORT}`)});
EOF

# 4. backend/middleware/auth.js
cat > backend/middleware/auth.js << 'EOF'
const jwt=require('jsonwebtoken');const auth=(req,res,next)=>{try{const token=req.headers.authorization?.split(' ')[1];if(!token){return res.status(401).json({success:false,message:'No token provided'})}const decoded=jwt.verify(token,process.env.JWT_SECRET||'CHANGE_THIS_SECRET');req.user=decoded;next


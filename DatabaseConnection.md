import mongoose from "mongoose";
import dotenv from "dotenv";
dotenv.config();

function connectDB() {
    mongoose.connect(process.env.MONGO_CONNECTION_URL, {
        useNewUrlParser: true,
        useUnifiedTopology: true
       
    });

    const connection = mongoose.connection;

    connection.once('open', () => {
        console.log('Database connected');
    }).on('error', (err) => {
        console.error('Connection failed:', err);
    });
}

export default connectDB;

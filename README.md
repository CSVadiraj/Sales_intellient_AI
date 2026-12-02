# MediBudAI - Medical Document Analysis System

A comprehensive medical document analysis system that uses AI to analyze PDF medical documents and provide structured insights.

## 🏥 Features

- **PDF Upload**: Drag-and-drop or click to upload medical documents
- **AI Analysis**: OpenAI GPT-4o/GPT-4o-mini powered medical document analysis
- **User Comments**: Add contextual notes to enhance AI analysis
- **Structured Reports**: Organized analysis with key findings, diagnoses, medications, and recommendations
- **Unique Tracking**: Each analysis gets a unique ID for tracking
- **Comprehensive Logging**: Complete activity logs with timestamps
- **File Storage**: Permanent storage of uploaded files and analysis results
- **Modern UI**: Clean, responsive interface with smooth animations
- **Real-time Processing**: Live updates during document processing
- **Download Reports**: Export analysis results as text files
- **Server Ready**: Deployment-ready with Docker support

## 🚀 Quick Start

### ⚡ 60-Second Setup

#### Option 1: Automated Setup (Recommended)

```bash
# Navigate to project directory
cd /Users/champ/Desktop/medi_budai

# Run automated setup
./setup.sh

# Add your OpenAI API key to .env file
# Edit .env and replace 'your_openai_api_key_here' with your actual key

# Start the application
python3 app.py
```

#### Option 2: Manual Setup

```bash
# Install dependencies
pip install -r requirements.txt

# Configure environment
cp .env.example .env  # (if you have an example file)
# Edit .env with your OpenAI API key

# Test setup
python3 test_scripts/test_setup.py

# Run application
python3 app.py
```

### 🔑 Getting Your OpenAI API Key

1. Go to [OpenAI Platform](https://platform.openai.com/api-keys)
2. Sign in or create account
3. Click "Create new secret key"
4. Copy the key and paste it in your `.env` file

### Prerequisites

- Python 3.8 or higher
- OpenAI API key
- Modern web browser
- 512MB RAM minimum
- 100MB storage + space for uploaded files
- Internet connection (for OpenAI API calls)

## 🎯 Using the Application

1. **Start the server**: `python3 app.py`
2. **Open browser**: Go to `http://localhost:5001` (or the configured port)
3. **Upload PDF**: Drag & drop or click to select a medical document
4. **Add Comments**: Optionally add contextual notes in the comments box
5. **Get Analysis**: Click "Analyze Document" and wait for AI processing
6. **Review Results**: View structured medical analysis with unique report ID
7. **Download Report**: Save the analysis as a text file

## 🔧 Configuration Options

### Environment Variables (.env)

```env
# Required
OPENAI_API_KEY=sk-your-api-key-here

# Flask Configuration
FLASK_HOST=0.0.0.0
FLASK_PORT=5001
FLASK_ENV=development
FLASK_DEBUG=True

# File Configuration
SECRET_KEY=your-secret-key
MAX_CONTENT_LENGTH=16777216  # 16MB max file size
UPLOAD_FOLDER=uploads
OUTPUT_FOLDER=output
LOGS_FOLDER=logs
```

### Supported File Types

- **PDF files only** (up to 16MB)
- Medical reports, lab results, prescriptions, discharge summaries, etc.

### Local Development

1. **Clone or download the project**
   ```bash
   cd /path/to/medi_budai
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure your API key**
   
   Edit the `.env` file and add your OpenAI API key:
   ```
   OPENAI_API_KEY=your_actual_openai_api_key_here
   ```

4. **Start the application**
   ```bash
   python app.py
   ```

5. **Open your browser**
   
   Navigate to `http://localhost:5001`

### Production Deployment

For production deployment on any server, see the detailed [DEPLOYMENT.md](DEPLOYMENT.md) guide.

**Quick production deployment:**
```bash
# 1. Upload files to your server
# 2. Run deployment script
./deploy.sh

# 3. Configure for production
cp .env.example .env
nano .env  # Set your API key and production settings

# 4. Start with production settings
FLASK_ENV=production FLASK_HOST=0.0.0.0 python app.py
```

**Docker deployment:**
```bash
docker-compose up -d
```

## 📁 Project Structure

```
medi_budai/
├── app.py                 # Flask backend application
├── requirements.txt       # Python dependencies
├── .env                  # Environment variables (configure this!)
├── wsgi.py               # WSGI entry point for production
├── Dockerfile            # Docker configuration
├── docker-compose.yml    # Docker Compose setup
├── setup.sh             # Automated setup script
├── deploy.sh            # Deployment automation
├── test_scripts/        # Test and utility scripts
│   ├── test_openai.py   # OpenAI API test script
│   └── test_setup.py    # Setup validation script
├── uploads/             # Uploaded files storage
├── output/              # Analysis results storage
├── logs/                # Application logs (JSON format)
├── static/
│   ├── css/
│   │   └── style.css    # Frontend styles
│   └── js/
│       └── app.js       # Frontend JavaScript
├── templates/
│   └── index.html       # Main HTML template
├── README.md            # This comprehensive guide
├── FEATURES.md          # Detailed feature documentation
└── DEPLOYMENT.md        # Production deployment guide
```

## 🔧 Configuration

## 🚨 Common Issues & Solutions

### Issue: "OpenAI API key not set"
**Solution**: Edit `.env` file and set your API key

### Issue: "Module not found" errors
**Solution**: Run `pip install -r requirements.txt`

### Issue: "Permission denied" on setup.sh
**Solution**: Run `chmod +x setup.sh`

### Issue: Port 5001 already in use
**Solution**: Kill other processes using port 5001 or change port in `.env` file

### Issue: File upload errors
**Solution**: Ensure file is PDF format and under 16MB

## 📊 Sample Analysis Output

The system provides structured medical analysis including:
- **Document Type**: Identifies the medical document type
- **Key Findings**: Important medical observations and test results
- **Diagnoses**: Listed conditions and diagnoses
- **Medications**: Prescribed drugs, dosages, and administration instructions
- **Follow-ups**: Recommended next steps and appointments
- **Risk Assessment**: Health risk evaluation and warnings
- **Summary**: Comprehensive overview of the medical document
- **Recommendations**: Actionable medical insights and advice

Each analysis includes:
- **Unique Report ID**: For tracking and reference
- **Processing Time**: How long the analysis took
- **Model Used**: Which AI model processed the document
- **Timestamp**: When the analysis was performed
- **User Comments**: Any additional context provided

### API Endpoints

- `GET /`: Main application page
- `POST /api/upload`: Upload and analyze medical document
- `GET /api/health`: Health check endpoint

## 🤖 AI Analysis Features

The system provides comprehensive analysis of medical documents including:

1. **Document Type Identification**: Automatically identifies the type of medical document
2. **Key Medical Findings**: Extracts and summarizes important medical observations
3. **Diagnosed Conditions**: Lists any diagnoses mentioned in the document
4. **Prescribed Medications**: Identifies medications and dosages
5. **Recommended Follow-ups**: Extracts follow-up care instructions
6. **Risk Assessment**: Provides risk analysis based on document content
7. **Summary and Recommendations**: Comprehensive overview and actionable insights

## 🛡️ Privacy & Security

- **File Validation**: Only PDF files accepted, with size limits (16MB max)
- **Secure Processing**: Files are processed locally and stored securely
- **Unique Tracking**: Each analysis gets a unique ID for organization
- **Comprehensive Logging**: All activities logged with timestamps
- **Encrypted Communication**: All OpenAI API communication is encrypted
- **Input Sanitization**: All user inputs are validated and sanitized
- **Secure File Handling**: Safe filename processing and storage

## ⚠️ Important Disclaimers

- **FOR EDUCATIONAL PURPOSES ONLY**
- **NOT A SUBSTITUTE FOR PROFESSIONAL MEDICAL ADVICE**
- **ALWAYS CONSULT HEALTHCARE PROVIDERS**
- **AI ANALYSIS MAY CONTAIN ERRORS**
- **NOT FOR CLINICAL DECISION MAKING**

## 📞 Need Help?

1. **Check Setup**: Run `python3 test_scripts/test_openai.py` to test your configuration
2. **View Logs**: Check terminal output and log files in the `logs/` folder
3. **Browser Console**: Press F12 to view frontend errors
4. **Documentation**: Check [FEATURES.md](FEATURES.md) and [DEPLOYMENT.md](DEPLOYMENT.md)

## 🎉 You're All Set!

Your MediBudAI system is ready to analyze medical documents with AI-powered insights.

**Next Steps:**
- Upload a sample PDF medical document
- Try adding comments to provide context
- Explore the unique tracking and logging features
- Download and review the generated reports
- Check the comprehensive logs in the `logs/` folder

## 🎨 Frontend Features

- **Responsive Design**: Works on desktop, tablet, and mobile
- **Drag & Drop**: Intuitive file upload interface
- **Real-time Feedback**: Loading animations and progress indicators
- **Error Handling**: User-friendly error messages
- **Export Functionality**: Download analysis results
- **Modern UI**: Clean, professional medical theme

## 📝 Usage Examples

### Basic Usage

1. **Upload Document**: Drag a PDF medical document onto the upload area or click to browse
2. **Wait for Analysis**: The system will process and analyze your document
3. **Review Results**: View the structured analysis results
4. **Download Report**: Export the analysis as a text file

### Supported Document Types

- Lab reports
- Radiology reports
- Discharge summaries
- Prescription records
- Medical consultation notes
- Pathology reports
- Any other medical PDF documents

## ⚠️ Important Disclaimers

- **Educational Purpose Only**: This tool is for informational and educational purposes only
- **Not Medical Advice**: Results should not replace professional medical consultation
- **Data Privacy**: Uploaded files are processed temporarily and then deleted
- **Accuracy**: AI analysis may not be 100% accurate - always verify with healthcare professionals

## 🔧 Development

### Running in Development Mode

```bash
# Set environment variables
export FLASK_ENV=development
export FLASK_DEBUG=True

# Run the application
python app.py
```

### API Testing

```bash
# Health check
curl http://localhost:5000/api/health

# Upload test (requires a PDF file)
curl -X POST -F "file=@test_document.pdf" http://localhost:5000/api/upload
```

## 🛠️ Customization

### Modifying AI Prompts

Edit the `analyze_medical_document()` function in `app.py` to customize the AI analysis prompts and response format.

### Styling Changes

Modify `static/css/style.css` to customize the appearance and branding.

### Adding New Features

- Add new API endpoints in `app.py`
- Extend the frontend in `static/js/app.js`
- Update the UI in `templates/index.html`

## 📚 Dependencies

### Backend
- **Flask**: Web framework
- **OpenAI**: AI analysis
- **PyPDF2**: PDF text extraction
- **Flask-CORS**: Cross-origin requests
- **python-dotenv**: Environment management

### Frontend
- **Vanilla JavaScript**: No frameworks required
- **Modern CSS**: Grid, Flexbox, animations
- **Web APIs**: File API, Fetch API

## 🤝 Contributing

This is a demonstration project. Feel free to fork and modify for your needs.

## 📄 License

This project is for educational and demonstration purposes.

## 🆘 Troubleshooting

### Common Issues

1. **OpenAI API Key Error**
   - Make sure you have set `OPENAI_API_KEY` in your `.env` file
   - Verify your API key is valid and has sufficient credits
   - Run `python3 test_scripts/test_openai.py` to test your API key

2. **File Upload Issues**
   - Ensure the file is a valid PDF
   - Check that file size is under 16MB
   - Verify the `uploads/` directory exists and has proper permissions

3. **Analysis Failures**
   - Check your internet connection
   - Verify OpenAI API status
   - Look at console logs and log files for detailed error messages

4. **Port Already in Use**
   - Change `FLASK_PORT` in `.env` file
   - Kill processes using the current port: `lsof -ti:5001 | xargs kill -9`

5. **Module Import Errors**
   - Ensure you're using the correct Python environment
   - Run `pip install -r requirements.txt` to install dependencies

### Logs and Debugging

- Check the terminal where you ran `python app.py` for server logs
- Review JSON log files in the `logs/` directory for detailed activity logs
- Open browser developer tools (F12) for frontend errors
- Enable Flask debug mode for detailed error pages
- Use `python3 test_scripts/test_openai.py` to test OpenAI connectivity

## 📞 Support

This is a comprehensive medical document analysis system for educational and demonstration purposes.

For issues:
1. Check the troubleshooting section above
2. Review the detailed documentation in FEATURES.md and DEPLOYMENT.md
3. Test your setup with `python3 test_scripts/test_openai.py`
4. Check log files in the `logs/` directory
5. Review the code comments for implementation details

---

**Made with ❤️ for medical AI education and demonstration purposes.**
**Happy analyzing! 🏥🤖**

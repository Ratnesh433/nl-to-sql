# 🚀 Advanced NL to SQL Converter

A powerful application that converts natural language queries to SQL using Google Gemini AI with **automatic table detection** and **smart JOIN generation**. Upload multiple CSV files and let AI intelligently determine which tables to use for your queries.

## ✨ **Key Features**

### 🔮 **AI-Powered Intelligence**
- **Google Gemini AI** integration for accurate NL to SQL conversion
- **Automatic table selection** - no need to manually choose tables
- **Smart JOIN detection** based on table relationships
- **Business concept understanding** (employees, projects, departments, etc.)

### 📁 **Advanced File Management**
- **Multiple CSV upload** support
- **Drag & drop** interface
- **Automatic encoding detection** (UTF-8, Latin-1, CP1252, ISO-8859-1)
- **Table relationship analysis** and visualization
- **Individual table deletion** and management

### 🎯 **Smart Query Processing**
- **Context-aware table selection** based on query content
- **Automatic JOIN generation** when multiple tables are needed
- **Fallback to rule-based system** if AI fails
- **Real-time upload progress** tracking

## 🏗️ **Architecture**

- **Frontend**: Next.js with React, Tailwind CSS
- **Backend**: FastAPI with Python
- **AI Engine**: Google Gemini AI (gemini-2.0-flash)
- **Database**: In-memory SQLite for query execution
- **File Processing**: Pandas for CSV parsing and analysis

## 🚀 **Quick Start**

### **1. Clone & Setup**
```bash
git clone <your-repo>
cd nl-to-sql
```

### **2. Backend Setup**
```bash
cd backend

# Create virtual environment
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Start backend server
python main.py
```

### **3. Frontend Setup**
```bash
cd frontend

# Install dependencies
npm install

# Start development server
npm run dev
```

### **4. Access Application**
- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:8000

## 🔑 **API Key Setup**

1. Get your **Google Gemini API key** from [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Update the `GEMINI_API_KEY` in `backend/main.py`:
```python
GEMINI_API_KEY = "your-api-key-here"
```

## 📊 **Usage Guide**

### **1. Upload CSV Files**
- **Drag & drop** multiple CSV files or click to select
- **Automatic encoding detection** handles various file formats
- **Real-time progress tracking** shows upload status
- **Table relationships** are automatically analyzed

### **2. Ask Natural Language Questions**
- **No table selection needed** - AI automatically detects relevant tables
- **Examples**:
  - "Show all employees"
  - "Count projects with high priority"
  - "Join employees and projects"
  - "Show departments with project budgets"

### **3. Execute Generated SQL**
- **Review AI-generated SQL** before execution
- **Automatic JOIN generation** for multi-table queries
- **Results displayed** in formatted tables

## 🧪 **Sample Queries to Test**

### **Single Table Queries**
- "Show all employees"
- "Count projects with high priority"
- "Find projects started this year"
- "Show average budget per project"

### **Multi-Table JOIN Queries**
- "Join employees and projects"
- "Show departments with project budgets"
- "Find employees working on high priority projects"
- "Calculate total budget per department"
- "List employees and their project assignments"

## 🔧 **API Endpoints**

### **File Management**
- `POST /upload-table` - Upload single CSV file
- `POST /upload-multiple-tables` - Upload multiple CSV files
- `GET /tables` - Get all loaded tables
- `DELETE /table/{table_name}` - Delete specific table

### **Query Processing**
- `POST /convert-nl-to-sql` - Convert NL to SQL with smart table selection
- `POST /execute-sql` - Execute SQL query and return results

## 🎨 **UI Features**

- **Modern gradient design** with smooth animations
- **Responsive layout** for all device sizes
- **Interactive drag & drop** file upload
- **Real-time status updates** and progress tracking
- **Table relationship visualization**
- **Sample data preview** for each table

## 🚨 **Troubleshooting**

### **Common Issues**

1. **"Module not found" errors**
   - Ensure virtual environment is activated
   - Run `pip install -r requirements.txt`

2. **File upload fails**
   - Check file is valid CSV format
   - Ensure file encoding is supported
   - Check file size limits

3. **Gemini API errors**
   - Verify API key is correct
   - Check API quota and limits
   - Ensure internet connection

4. **Frontend not connecting**
   - Verify backend is running on port 8000
   - Check CORS settings
   - Restart both servers

### **Debug Mode**
The backend includes comprehensive logging:
- 🔍 Query analysis
- 📊 Table selection
- 🤖 Gemini AI calls
- 🔄 Fallback system activation

## 🔮 **How Smart Table Selection Works**

### **1. Explicit Table Mentions**
- If query mentions specific table names, use those tables

### **2. Business Concept Detection**
- Maps business terms to relevant tables:
  - "employee" → employees table
  - "project" → projects table
  - "department" → employees + projects tables

### **3. JOIN Detection**
- Keywords like "join", "combine", "together" trigger multi-table selection

### **4. Relationship Analysis**
- Automatically detects foreign key relationships
- Includes related tables when needed

## 🚀 **Advanced Features**

### **Automatic JOIN Generation**
- **Table aliases** for clean SQL
- **Relationship-based JOINs** using detected foreign keys
- **Multi-table aggregation** with GROUP BY

### **Smart Fallback System**
- **Rule-based conversion** if Gemini AI fails
- **Pattern matching** for common query types
- **Graceful degradation** ensures app always works

### **Performance Optimization**
- **In-memory SQLite** for fast query execution
- **Efficient CSV parsing** with multiple encoding support
- **Smart caching** of table relationships

## 🤝 **Contributing**

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 **License**

This project is licensed under the MIT License.

## 🙏 **Acknowledgments**

- **Google Gemini AI** for powerful NL to SQL conversion
- **FastAPI** for high-performance backend
- **Next.js** for modern frontend framework
- **Tailwind CSS** for beautiful UI components

---

**Built with ❤️ using Next.js, FastAPI, and Google Gemini AI** 
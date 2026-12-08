# Band Inventory & Equipment Tracking
A web app that lets band directors track instruments, uniforms, and equipment, and who has which item

## <b>Project Overview</b>

### Application Name: Loan Ranger
**This project is a <b>database-driven web application</b>

### Problem to Solve:
Band directors and other equipment managers may struggle to keep track of all equipment. For example, one student may have checked out multiple instruments or may be using multiple pieces of equipment. Another scenario is that one uniform has separate parts (i.e., jacket, pants, and cape) assigned numbers (such as 101, 178, 222, etc., that correspond to sizes), but one student may have a jacket from one uniform and pants from another. Having one place to be able to track everything would be very convenient for the person in charge.

### Intended Users:
Band directors, staff, or student leaders who need to review inventory to add new equipment or disregard old equipment, and see who has what equipment.

### Planned Features:
Track inventory of instruments, equipment, uniforms, and folders <br>
Track the conditions of inventory (i.e., Excellent, Great, Good, Poor) <br>
Track the qualities of [maybe just instruments and some equipment] (i.e., Professional, Intermediate, Beginner) <br>

### Planned Technologies:
<table>
  <thead>
    <tr>
      <th scope="col">Technology</th>
      <th scope="col">Purpose</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Python</td>
      <td>Main programming language</td>
    </tr>
    <tr>
      <td>Streamlit</td>
      <td>Web interface and application framework</td>
    </tr>
    <tr>
      <td>Supabase</td>
      <td>Data Storage (Online)</td>
    </tr>
    <tr>
      <td>SQL</td>
      <td>Data Storage Fallback (Local Storage) & Secondary programming language</td>
    </tr>
  </tbody>
</table>

### Data/Model Plan:
<b>Student</b>: ID, Name, Email <br>

<b>Staff:</b> ID, Name (of Director, Assistants, or Student Leaders) <br>

<b>Instrument:</b> ID, Name (Flute, Bass Clarinet, Baritone Saxophone, String Bass, etc.), Condition, Quality, Status <br>

<b>Equipment:</b> ID, Name (Mutes, Mics, Drum Sticks, Mallets), Status <br>

<b>UniformPiece:</b> ID, Part (Shako, Jacket, Bibbers, Gauntlet), Number (can be blank), Size (can be blank), Status <br>

<b>Folder:</b> ID, Number, Student ID (can be blank because not all folders are used) <b>(No Checkout because students pick them up themselves, and they are expected to return them within a timeframe)</b> <br>

<b>Checkout:</b> ID, Item Type (Instrument, Equipment, UniformPiece), Item ID (ID in item's table), Student ID, Date Checked Out, Date Checked In (blank until returned), Checked Out By (Staff), Checked In By (Staff) (blank until returned) <br>

### Preliminary Interface Sketch:
<figure>
  <figurecaption>Example of the Dashboard Page</figurecaption>
  <img src="streamlit-dash.png" alt="Example of Dashboard Page:">
</figure>

<figure>
  <figurecaption>Sketch of Checkout Page</figurecaption>
  <img src="streamlit-out.png" alt="Sketch of Checkout Page:">
</figure>

<figure>
  <figurecaption>Sketch of Student Page</figurecaption>
  <img src="streamlit-stu.png" alt="Sketch of Student Page:">
</figure>

### Anticipated Challenges:
Modeling uniforms as separate parts, since most students have mismatched numbers. <br>
Preventing one item from being checked out more than once. <br>
Handling retired items without losing history. <br>
Possibly importing inventory from existing spreadsheets. <br>

### Entity-Relation Database:
<figure>
  <figurecaption>Sketch of ERD Diagram</figurecaption>
  <img src="Loan_Ranger_ERD.png">
</figure>

### Running the Application:
## 6. Installation and Running the Application

The Band Inventory application is built using Python, Streamlit, and Supabase PostgreSQL. Follow the instructions below to access or run the application.

#### Option 1: Run the Deployed Application
The application is hosted through Streamlit Community Cloud, so you do not need to install anything. <br>

Open this link: <br>
https://cis-3400-advanced-programming-project-2-j6uqxgmfxxikdqduipiav9.streamlit.app/

#### Option 2: Run the Application Locally

**Step 1: Clone the GitHub repository**

Open a terminal and run:

```bash
git clone https://github.com/arosales23/CIS-3400-Advanced-Programming-Project-2.git
```

Navigate into the project folder:

```bash
cd CIS-3400-Advanced-Programming-Project-2
```

**Step 2: Install the required dependencies**

Install the Python packages listed in `requirements.txt`:

```bash
pip install -r requirements.txt
```

**Step 3: Configure the Supabase database connection**

The application uses Supabase PostgreSQL to store inventory and student information.

1. Create or access a Supabase project.
2. Make sure the database has the required seven tables and schema.
3. Create a `.streamlit` folder in the project directory if one does not already exist.
4. Inside that folder, create a file named `secrets.toml`.
5. Add your Supabase database connection string:

```toml
DATABASE_URL = "your-supabase-connection-string"
```

Replace the placeholder with your own Supabase connection string. Never share or commit your database password or connection credentials.

**Step 4: Start the application**

In the terminal, run:

```bash
streamlit run app.py
```

Streamlit will provide a local URL, usually:

```text
http://localhost:8501
```

Open that URL in your web browser to use the application.

**Important:** The application requires a working Supabase database connection. Anyone running their own copy locally must configure their own Supabase project and database connection before starting the application.

### Testing and Validation:
<table>
  <tr>
    <th>Test</th>
    <th>Expected Result</th>
    <th>Actual Result</th>
  </tr>
  <tr>
    <td>Normal user input</td>
    <td>Application processes input</td>
    <td>Passed. The application successfully saves inventory, student, and staff information. New records remain saved after refreshing.</td>
  </tr>
  <tr>
    <td>Invalid or missing input</td>
    <td>Helpful error message</td>
    <td>Partially tested. The application includes input validation and error handling. Additional testing is needed for all invalid or missing input scenarios.</td>
  </tr>
  <tr>
    <td>Model/database/API interaction</td>
    <td>Correct response</td>
    <td>Passed. The application successfully connects to Supabase, retrieves records, and saves changes across all seven database tables.</td>
  </tr>
  <tr>
    <td>Additional feature</td>
    <td>Feature works correctly</td>
    <td>Passed. The checkout system assigns instruments to students, updates item availability, and preserves checkout information after refreshing.</td>
  </tr>
</table>

### AI-Assisted Development Disclosure:
Claude and ChatGPT were used for this project

### AI Usage:
AI was used to:
Aid the framework of the application <br>
Clean overlaps within tables
Create app.py and edit database files
Create most data records

### Student Contributions:
Problem and solution <br>
Created tables, attributes, and some entries <br>
Band concepts (such as separate uniform parts, equipment qualities, etc.) <br>
Testing <br>
I reviewed, tested, and can explain the code and technologies used in my application, including code developed with AI assistance.

### Challenges & Lessons Learned:
Challenges: <br>
Transferring the database from local to online <br>
Data persistence <br>
Troubleshooting errors <br>

Lessons Learned: <br>
Database management <br>
Cloud database integration <br>
Data persistence <br>
Testing <br>

### Application Screenshots:
<figure>
  <figurecaption>Dashbaord Page:</figurecaption>
  <img src="Dashboard_Actual.png" alt="Dashboard Page">
</figure>
<figure>
  <figurecaption>Student Page:</figurecaption>
  <img src="Students Actual.png" alt="Student Page">
</figure>

### Project Links:
GitHub Repository: <br>
https://github.com/arosales23/CIS-3400-Advanced-Programming-Project-2
Deployed Application: <br>
https://cis-3400-advanced-programming-project-2-j6uqxgmfxxikdqduipiav9.streamlit.app/

### Future Improvements:
1. Add a way that allows data to be edited without the need to have the database application open at all times
2. Use more restrictions, such as specific email addresses, name length, etc.
---

#### Documentation Timeline:
- **Deliverable 1 – November 16:** Complete the project overview, planned features, proposed technologies, preliminary architecture diagram, and planned project structure. These are planning sections and may change as development progresses.
- **Deliverable 2 – November 23:** Update the README to reflect implementation progress and initial testing.
- **Final Deliverable – December 8:** Complete all sections, verify setup instructions, add screenshots, and provide final links.

### Application Showcase:
<a href="Loan Ranger.pptx">PowerPoint Presentation Showcasing Application</a>

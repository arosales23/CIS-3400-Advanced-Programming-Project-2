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
      <td>SQL</td>
      <td>Secondary programming language to store, retrieve, update, and manage data</td>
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
      <td>Data Storage Fallback (Local Storage)</td>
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

[On Checked Out/In By, add dropdown menu]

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

### Demo of Web Application:
<a href="https://cis-3400-advanced-programming-project-2-j6uqxgmfxxikdqduipiav9.streamlit.app/">Web Application</a>

### Future Improvements:
1. Add a way that allows data to be edited without the need to have the database application open at all times
2. Use more restrictions, such as specific email addresses, name length, etc.
---

#### Documentation Timeline
- **Deliverable 1 – November 16:** Complete the project overview, planned features, proposed technologies, preliminary architecture diagram, and planned project structure. These are planning sections and may change as development progresses.
- **Deliverable 2 – November 23:** Update the README to reflect implementation progress and initial testing.
- **Final Deliverable – December 8:** Complete all sections, verify setup instructions, add screenshots, and provide final links.

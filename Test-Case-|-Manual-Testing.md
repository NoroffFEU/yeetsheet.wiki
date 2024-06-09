# Test Case | Manual Testing

## Test run summary
<table>
  <tr>
    <th>Test Date</th>
    <th>QA Tester</th>
    <th>Browser</th>
    <th>Secondary Device</th>
    <th>Passed</th>
    <th>Failed</th>
    <th>Skipped</th>
    <th>Total</th>
    <th>Issues</th>
  </tr>  
  <tr>
    <td>03.06.24</td>
    <td><a href="https://github.com/Malkenes">Malkenes</a></td>
    <td>Chrome</td>
    <td>Iphone 11</td>
    <td>2</td>
    <td>4</td>
    <td>5</td>
    <td>11</td>
    <td>
       <a href="https://github.com/NoroffFEU/yeetsheet/issues/39">#39</a><br>
       <a href="https://github.com/NoroffFEU/yeetsheet/issues/40">#40</a><br>
       <a href="https://github.com/NoroffFEU/yeetsheet/issues/41">#41</a><br>
       <a href="https://github.com/NoroffFEU/yeetsheet/issues/42">#42</a>
    </td>
  </tr>
  <tr>
    <td>05.06.24</td>
    <td><a href="https://github.com/LillKonst">Konst</a></td>
    <td>Chrome</td>
    <td>Samsung Galaxy S21</td>
    <td>2</td>
    <td>4</td>
    <td>5</td>
    <td>11</td>
    <td>
       <a href="https://github.com/NoroffFEU/yeetsheet/issues/52">#52</a><br>
       <a href="https://github.com/NoroffFEU/yeetsheet/issues/54">#54</a>
    </td>
  </tr>
 <tr>
    <td>06.06.24</td>
    <td><a href="https://github.com/Malkenes">Malkenes</a></td>
    <td>Chrome</td>
    <td>Iphone 11</td>
    <td>2</td>
    <td>6</td>
    <td>11</td>
    <td>19</td>
    <td>
       <a href="https://github.com/NoroffFEU/yeetsheet/issues/61">#61</a><br>
       <a href="https://github.com/NoroffFEU/yeetsheet/issues/62">#62</a><br>
       <a href="https://github.com/NoroffFEU/yeetsheet/issues/63">#63</a><br>
       <a href="https://github.com/NoroffFEU/yeetsheet/issues/64">#64</a><br>
       <a href="https://github.com/NoroffFEU/yeetsheet/issues/65">#65</a>
    </td>
  </tr>
 <tr>
    <td>07.06.24</td>
    <td><a href="https://github.com/LillKonst">Konst</a></td>
    <td>Chrome</td>
    <td>Samsung Galaxy S21</td>
    <td>3</td>
    <td>6</td>
    <td>10</td>
    <td>19</td>
    <td>
       <a href="https://github.com/NoroffFEU/yeetsheet/issues/52">#52</a><br>
       <a href="https://github.com/NoroffFEU/yeetsheet/issues/54">#54</a>
    </td>
  </tr>
</table>

## Test case

<table>
  <tr>
    <th>Test Case ID</th>
    <th>Objective</th>
    <th>Steps</th>
    <th>Expected Results</th>
    <th>Priority</th>
  </tr>
    <tr>
        <th>Test suite | UI/UX</th>
    </tr>
  <tr>
    <td>TC_NAV_001</td>
    <td>Verify intuitive navigation through the application</td>
    <td>1. Open the application <br> 2. Examine navigation menu</td>
    <td>1. The navigation menu is easy to locate and use <br> 2. Menu items are clearly labeled and logically organized <br> 3. There are no empty links</td>
    <td>P2</td>
  </tr>
  <tr>
    <td>TC_NAV_002</td>
    <td>Verify intuitive navigation within the spreadsheet.</td>
    <td>1. Navigate to the spreadsheet  <br> 2. Attempt to navigate inside the spreadsheet with common keyboard shortcuts (example arrows) <br> 3. Attempt to navigate outside the spreadsheet with common keyboard shortcuts (example arrow up in cell A1) </td>
    <td>1. The spreadsheet navigation is easy to use <br> 2. Cannot navigate outside spreadsheet</td>
    <td>P4</td>
  </tr>
  <tr>
    <td>TC_LAYOUT_001</td>
    <td>Verify consistency of layout across different spreadsheets</td>
    <td>1. Navigate to the spreadsheet <br> 2. Take a snapshot of the spreadsheet <br> 3. Open a different spreadsheet </td>
    <td>1. The layout elements are consistent across different spreadsheets <br> 2. Elements such as buttons, forms, and links are consistently positioned on the page </td>
    <td>P2</td>
  </tr>
  <tr>
    <td>TC_VISUAL_001</td>
    <td>Verify clear visual hierarchy of information presentation</td>
    <td>1. Scan page elements <br> 2. Assess heading structure <br> 3. Evaluate font styles and sizes <br> 4. Examine color contrast </td>
    <td>1. Important information is clearly emphasized and presented in a hierarchical manner <br> 2. Headings effectively guide users to different sections of the page <br> 3. Font styles and sizes help distinguish important content <br> 4. Color contrasts are used effectively to draw attention </td>
    <td>P2</td>
  </tr>
  <tr>
    <td>TC_VISUAL_002</td>
    <td>Verify clear visual cell value</td>
    <td>1. Navigate to spreadsheet <br> 2. Enter a long string into any cell <br> 3. Click outside cell <br> 4. Observe spreadsheet layout</td>
    <td>1. Spreadsheet layout stays consistent </td>
    <td>P2</td>
  </tr>
  <tr>
    <td>TC_READABILITY_001</td>
    <td>Verify readability of text content in the application</td>
    <td>1. Scan text content</td>
    <td>1. Text content is presented in a manner that is easy to read and comprehend <br> 2. Lines of text maintain an optimal length for readability <br> 3. Paragraph spacing enhances readability by preventing text from appearing crowded</td>
    <td>P2</td>
  </tr>
  <tr>
    <td>TC_READABILITY_002</td>
    <td>Verify readability of text content in form inputs</td>
    <td>1. Scan input element <br> 2. attempt to enter values into them</td>
    <td>1. Input value is easy to read</td>
    <td>P2</td>
  </tr>
  <tr>
    <td>TC_RESPONSIVE_001</td>
    <td>Verify responsiveness of the application across different screen sizes</td>
    <td>1. Simulate different screen sizes by resizing the browser window </td>
    <td>1. The application is responsive and adapts seamlessly to various screen sizes <br> 2. The layout adjusts dynamically, maintaining readability and usability on different screen sizes <br> 3. Media elements are appropriately scaled and displayed without distortion </td>
    <td>P3</td>
  </tr>
  <tr>
    <td>TC_RESPONSIVE_002</td>
    <td>Verify responsiveness of the application across different devices</td>
    <td>1. Open the application on secondary device (example phone) <br>2. Verify that all interactive elements, such as buttons and links, are easily accessible and usable</td>
    <td>1. All interactive elements remain accessible and usable</td>
    <td>P2</td>
  </tr>
  <tr>
    <td>TC_FEEDBACK_001</td>
    <td>Verify provision of clear feedback for cell interactions</td>
    <td>1. Navigate to the spreadsheet <br> 2. Hover over A1 cell <br> 3. Click A1 cell </td>
    <td>1. Application provides clear indication that cells are editable <br> 2. Application provides clear indication that A1 cell is in focus <br> 3. Function editor is displaying functions associated with A1 cell  </td>
    <td>P2</td>
  </tr>
  <tr>
    <td>TC_FEEDBACK_002</td>
    <td>Verify provision of clear feedback for user actions</td>
    <td>1. Scan page for button elements <br>2. Initiate an action by clicking the button element <br>3. Observe feedback </td>
    <td>1. Application provides clear and timely feedback for user actions <br> 2. Success feedback is provided when actions are completed successfully <br>3. Error feedback is provided when actions encounter errors, including guidance on resolution </td>
    <td>P2</td>
  </tr>
  <tr>
    <td>TC_ACCESIBILITY_001</td>
    <td>Verify accessibility features of the application for users with disabilities</td>
    <td>1. Activate Wave evaluation tool</td>
    <td>1. 0 Errors</td>
    <td>P4</td>
  </tr>
  <tr>
    <td>TC_SEARCH_001</td>
    <td>Verify that users can search for data in the cells of the spreadsheet and that the relevant data is displayed correctly</td>
    <td>1. Enter "Im a search test" into a cell outside viewport <br>2. Navigate to search form <br>3. Enter "Im a search test" and submit form <br>4. observe spreadsheet and search form </td>
    <td>1. Application provides clear indication that search input matches a cell value <br>2. Application is able to guide user to matching cell</td>
    <td>P3</td>
  </tr>
  <tr>
    <td>TC_SEARCH_002</td>
    <td>Verify that users can understand search form</td>
    <td>1. Open an empty spreadsheet <br> 2. Navigate to search form <br> 3. attempt to submit a search input </td>
    <td>1. Application provides clear feedback when there are no search results, including guidence on resolution</td>
    <td>P3</td>
  </tr>
    <tr>
        <th>Test suite | Offline</th>
    </tr>
    <tr>
        <td>TC_OFFLINE_MODE_001</td>
        <td>Verify that the applications UI stays consistent in offline mode </td>
        <td>1. Take a snapshot of the application with network connection  <br> 2. Take a snapshot of the application without network connection  <br> 3. Compare snapshots </td>
        <td>1. Page elements like fonts, icons and images are present or adequately compensated for </td>
        <td>P4</td>
    </tr>
    <tr>
        <td>TC_OFFLINE_SAVE_001</td>
        <td>Verify that the application saves changes while offline</td>
        <td>1. Open the application without network connection <br>2. Enter "test" into A1 cell <br>3. Close the application <br>4. Open the application with network connection</td>
        <td>1. A1 Cell value is "test"</td>
        <td>P3</td>
    </tr>
    <tr>
        <th>Test suite | File Operations</th>
    </tr>
    <tr>
      <td>TC_IMPORT_001</td>
      <td>Verify that application can import supported files</td>
      <td>1. Locate import file button <br>2. Click import file button <br>3. import a CSV/JSON file </td>
      <td>1. Application provides guidence on what file types can be imported<br> 2. Application provides feedback if file has been succesfully imported <br>3. Error feedback is provided when import encounter errors, including guidance on resolution </td>
      <td>P3</td>
    </tr>
    <tr>
      <td>TC_IMPORT_002</td>
      <td>Verify that the application cannot import unsupported files</td>
      <td>1. Locate import file button <br>2. Click import file button <br>3. attempt to import a doc file </td>
      <td>1. Error feedback is provided when an unsupported filetype is imported <br>2. Spreadsheet remains unchanged </td>
      <td>P5</td>
    </tr>
    <tr>
      <td>TC_EXPORT_001</td>
      <td>Verify that the application can export files correctly</td>
      <td>1. Locate export file button <br>2. export file as CSV <br>3. import file in a common spreadsheet application (Excel/Google sheets) </td>
      <td>1. Application provides feedback when an export is succesful or encounters an error <br> 2. Imported file is readable in common spreadsheet applications</td>
      <td>P5</td>
    </tr>
</table>

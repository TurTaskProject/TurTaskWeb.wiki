
## Goals

Goal of this Iteration is to **Finish Kanban and Calendar UI + Can fully retrieve data from DRF to show on those board, Now, User must be able to do CRUD on their tasks and develope Eisenhower Matrix UI. Google Calendar API will be able to retrieve data from DRF**


## Feature

#### Backend
<table>
    <thead>
        <tr>
            <th>Task</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Security Measures</td>
            <td>
                 - Implement secure password hashing.
                 <br>- Set up account lockout mechanisms for multiple failed login attempts.</br>
                 <br>- Ensure secure session management.</br>
            </td>
        </tr>
        <tr>
            <td>Provide API for analytic data</td>
            <td>To use with dashboard, It need to provide various analytic data such as finish rate, streak of habits</td>
        </tr>
        <tr>
            <td>Provide API endpoints for Habit and Recurrence Tasks</td>
            <td>Currently, we have only Todo tasks API, implement more API</td>
        </tr>
    </tbody>
</table>

#### Frontend 
<table>
    <thead>
        <tr>
            <th>Task</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Enhance User Interface</td>
            <td>- Use responsive design principles for various screen sizes.
                <br>- Add clear error messages for incorrect login attempts.</br> 
                <br>- Implement password strength validation.</br>
                <br>- Include "Remember Me" and "Forgot Password" functionalities.</br>
            </td>
        </tr>
        <tr>
            <td>Welcome Message and navigation</td>
            <td>- Design a welcoming home page with a user-friendly message.
                <br>- Include a navigation bar to easily access other sections.</br>
            </td>
        </tr>
        <tr>
            <td>Add other functionality components such as button to add tasks</td>
            <td>To add tasks, we need button to create new tasks and add action that will popup a modal to update tasks If user click on task card in Kanban</td>
        </tr>
    </tbody>
</table>

#### Additional

<table>
    <thead>
        <tr>
            <th>Refactoring Code and Clean some duplicate codes</th>
        </tr>
    </thead>
</table>

## Criteria

- [x] 90-100% Kanban + Calendar UI
- [x] Can retreive tasks data from DRF and show on Calendar and Kanban
- [x] 30-40% of Eisenhower Matrix
- [x] Write task from ours model on google calendar
- [x] Refactoring 70-80% of code, apply Prettier Formatter for JS
- [ ] API endpoints for User's analytic

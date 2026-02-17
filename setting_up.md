# Setting Up the Project

## Prerequisites
- Node.js and npm installed on your system
- A code editor (VS Code recommended)

## Installation Steps

1. **Navigate to the project directory:**
   ```bash
   cd path/to/317.1.1ASSIGNMENT
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```
   This will install TypeScript and any other required packages.

3. **Build the TypeScript code:**
   ```bash
   npm run build
   ```
   This compiles `src/index.ts` to `dist/index.js`.

4. **Watch mode (optional):**
   ```bash
   npm run watch
   ```
   This automatically recompiles TypeScript when you make changes.

5. **View the output:**
   - Open `index.html` in your web browser
   - Open the browser console (F12 or right-click > Inspect > Console tab)
   - You should see the output from your TypeScript code

## Project Structure

```
317.1.1ASSIGNMENT/
├── src/
│   ├── index.js          (Original JavaScript with bugs)
│   └── index.ts          (Corrected TypeScript version)
├── dist/                 (Compiled JavaScript output - created by npm run build)
├── index.html            (HTML file that loads the compiled code)
├── package.json          (Project configuration)
├── tsconfig.json         (TypeScript configuration)
├── setting_up.md         (This file)
└── README.md             (Project overview)
```

## Troubleshooting

- **Module not found error**: Make sure you've run `npm install`
- **TypeScript errors in VS Code**: Install the "TypeScript and JavaScript Language Features" extension
- **Blank console output**: Make sure the dist folder was created and the script tag in index.html paths to it correctly

## Next Steps

Follow the instructions in the assignment to:
1. Convert index.js to TypeScript
2. Fix errors using TypeScript's type checking
3. Create the generic NCycle class
4. Run the provided tests

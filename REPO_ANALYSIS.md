# Shoonya Frontend Repository Analysis

## 1. High-Level Overview
**Shoonya Frontend** is the user interface for the Shoonya platform, an open-source data annotation and labeling tool developed by AI4Bharat. It is specifically designed to facilitate large-scale data labeling across various domains, with a strong emphasis on Indian languages. The platform supports multiple types of annotation tasks, including text, audio, and image labeling, and integrates with Label Studio for its core annotation capabilities.

---

## 2. Technical Stack
- **Core Framework**: [React 18.1.0](https://react.dev/)
- **State Management**: [Redux](https://redux.js.org/) with `redux-thunk` for asynchronous actions and `redux-persist` for state persistence.
- **UI & Styling**: [Material-UI (MUI) v5](https://mui.com/) for components and theming.
- **Routing**: [React Router v6](https://reactrouter.com/) using `HashRouter` for client-side navigation.
- **API Communication**: [Axios](https://axios-http.com/) wrapped in a custom transport layer.
- **Annotation Engine**: [@heartexlabs/label-studio](https://labelstud.io/) (LSF) integration.
- **Visualization**: [Chart.js](https://www.chartjs.org/) and [Recharts](https://recharts.org/) for analytics and progress tracking.
- **Multimedia**: [Wavesurfer.js](https://wavesurfer-js.org/) and [WFPlayer](https://github.com/zhw2590582/wfplayer) for audio/video transcription tasks.

---

## 3. Repository Structure & Design Patterns
The project follows a modular structure, separating business logic from the presentation layer using a variation of the **Container/Component pattern**.

### Key Directory Breakdown
- `src/ui/pages/container/`: Contains components that are "connected" to the Redux store. These components handle data fetching, logic, and pass data down to presentational components.
- `src/ui/pages/component/`: Reusable, "dumb" components focused solely on rendering the UI.
- `src/redux/`:
  - `actions/`: Redux actions. It includes a specialized `api/` subdirectory for encapsulating API requests as classes and an `apitransport/` for handling the actual network logic.
  - `reducers/`: Redux reducers for state updates.
  - `store/`: Redux store configuration.
- `src/config/`: Application configuration (e.g., API base URLs in `config.js`, localization in `localisation.js`).
- `src/constants/`: Global constants and action types.
- `src/utils/`: Shared utility functions like authentication helpers (`utils.js`).
- `src/web.route.js`: The central routing configuration for the entire application.

---

## 4. Development & Contribution Guide

### Local Setup
1. **Clone the repository**:
   ```bash
   git clone --recursive https://github.com/AI4Bharat/Shoonya-Frontend.git
   ```
2. **Install dependencies**:
   ```bash
   npm install
   ```
3. **Environment Configuration**: Check `src/config/config.js` to see how environment variables are used. You may need to create a `.env` file to point to your backend.

### Running the App
- **Development Mode**:
  ```bash
  npm start
  ```
  The app will be available at `http://localhost:3000`.
- **Production Build**:
  ```bash
  npm run build
  ```

### Key Development Workflows
- **Adding a New Page**:
  1. Create a new folder in `src/ui/pages/container` for the page logic.
  2. Create presentational components in `src/ui/pages/component` if needed.
  3. Define a new route in `src/web.route.js`.
- **API Integration**:
  - The project uses a custom API class pattern. Extend the base `API` class found in `src/redux/api.js`, implement `getBody`, `getHeaders`, and `getPayload`, then dispatch it via `APITransport`.
- **Theming**: The app's visual style is governed by the MUI theme in `src/ui/theme/theme.js`.

---

## 5. Backend Integration
The frontend connects to the Shoonya backend via REST APIs.

- **Backend Repository**: The core backend logic is located in the main [Shoonya Repository](https://github.com/AI4Bharat/Shoonya). You will likely need to clone and set up this repository if you wish to run a full local instance of the platform.
- **API Configuration**: The API base URL is configured in `src/config/config.js`. By default, it points to a hosted instance (`https://backend.prod2.shoonya.ai4bharat.org`).
- **Local Development**: To point the frontend to a local backend instance, you should update the `BASE_URL` in `src/config/config.js` or use environment variables if the project is configured to support them (check `.env`).

---

## 6. Testing
The project uses Jest and React Testing Library.
- Run tests: `npm test`
- Configuration can be found in `src/setupTests.js`.

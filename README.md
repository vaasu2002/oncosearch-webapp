# OncoSearch Web Application

```
src/
├── app/
│   ├── layout.tsx                 # Root layout
│   ├── page.tsx                   # Main entry point (uses OncoSearchApp)
│   └── globals.css                # Global styles
│
├── components/
│   ├── layout/
│   │   ├── Sidebar.tsx           # Sidebar navigation component
│   │   └── Header.tsx            # Top header with search
│   │
│   ├── dashboard/
│   │   ├── DashboardView.tsx     # Main dashboard container
│   │   ├── RecentPatients.tsx    # Recent patients list
│   │   ├── PatientCard.tsx       # Individual patient card
│   │   └── StudiesGrid.tsx       # New studies section
│   │
│   ├── patient/
│   │   ├── PatientDetailView.tsx      # Patient detail container
│   │   ├── PatientHeader.tsx          # Patient info header
│   │   ├── PatientTabs.tsx            # Tab navigation
│   │   ├── TestHistoryTimeline.tsx    # Test history timeline view
│   │   ├── TestDetailsView.tsx        # Detailed test view
│   │   ├── TreatmentHistoryTimeline.tsx  # Treatment timeline
│   │   └── TreatmentDetailsView.tsx   # Detailed treatment view
│   │
│   └── ui/
│       ├── Button.tsx            # Reusable button component
│       ├── Card.tsx              # Reusable card component
│       ├── Badge.tsx             # Status badges
│       └── Input.tsx             # Form inputs
│
├── types/
│   ├── index.ts                  # Export all types
│   ├── patient.ts                # Patient related types
│   ├── test.ts                   # Test related types
│   ├── treatment.ts              # Treatment related types
│   └── study.ts                  # Study related types
│
├── data/
│   ├── mockPatients.ts           # Mock patient data
│   ├── mockStudies.ts            # Mock studies data
│   ├── mockTests.ts              # Mock test data
│   └── mockTreatments.ts         # Mock treatment data
│
├── hooks/
│   ├── usePatientData.ts         # Custom hook for patient operations
│   ├── useSearch.ts              # Search functionality hook
│   └── useNavigation.ts          # Navigation state management
│
├── lib/
│   ├── utils.ts                  # Utility functions
│   └── constants.ts              # App constants
│
└── styles/
    └── tailwind.config.js        # Tailwind configuration
```
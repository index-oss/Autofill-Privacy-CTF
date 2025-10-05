### autofill-privacy-ctf/
├── README.md                      # Project overview (you already have this)
├── LICENSE                         # License (MIT / CC-BY / org choice)
├── docker-compose.yml              # Compose for sandbox services
├── Dockerfile                      # Base image for the vulnerable web app
├── .env.example                    # Environment variables for local dev
├── seed/
│   ├── accounts.md                 # Seed test accounts & creds (synthetic)
│   ├── flags.json                  # Generated flags for each challenge
│   └── seed-data.sql               # DB seed script (dummy data)
│
├── app/                            # Vulnerable web app (local-only)
│   ├── src/
│   │   ├── server.js               # Minimal server (Express/Flask/etc.)
│   │   ├── routes/
│   │   │   ├── auth.js
│   │   │   ├── profile.js
│   │   │   └── captcha.js
│   │   └── views/
│   │       ├── index.html
│   │       ├── profile.html        # contains deliberate autofill/hidden-field issues
│   │       └── admin.html
│   ├── Dockerfile                  # App-specific dockerfile (if different)
│   └── package.json / requirements.txt
│
├── instructor/                     # Tools for organizers / instructors
│   ├── generate_flags.sh           # Flag generator script
│   ├── flags.db / flags.json       # Instructor reference (do not commit secrets)
│   ├── checker/                    # Flag-checker service or scripts
│   │   └── check_flag.py
│   └── answer_keys.md              # Solutions + scoring rubrics
│
├── docs/
│   ├── setup.md                    # Full setup & docker-compose instructions
│   ├── rules.md                    # Rules, scope, and AUP
│   ├── hints.md                    # Tiered hints per challenge
│   └── devtools-quickstart.md      # Short DevTools guide for participants
│
├── challenges/
│   ├── hidden-treasure/
│   │   ├── README.md               # Challenge description & flag format
│   │   ├── challenge.html
│   │   └── validator.sh            # Optional local validator for instructor
│   ├── autofill-misuse/
│   │   └── README.md
│   └── mock-captcha/
│       └── README.md
│
├── platform/                       # Optional scoreboard & submission portal
│   ├── scoreboard/                 # Local-only scoreboard app (Flask/Express)
│   └── submissions.sql
│
├── ci/
│   └── healthchecks/               # Startup checks for docker-compose
│       └── check_env.sh
│
├── slides/                         # Slide templates & teaching materials
│   └── instructor-slides.md
│
├── tests/                          # Automated tests for fixes
│   └── test_no_client_secrets.py
│
├── tools/
│   ├── check_env.sh
│   └── create_user.sh
│
└── misc/
    ├── CODE_OF_CONDUCT.md
    ├── ACCEPTABLE_USE.md
    └── CONTACT.md

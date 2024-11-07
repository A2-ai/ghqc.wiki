# Installation

Step 1: Install ghqc
```
install.packages("ghqc", repos = c("https://a2-ai.r-universe.dev", getOption("repos")))
```

Step 2: Run the setup interactive session
```
ghqc::setup_ghqc()
```

Step 3: Input `https://github.com/A2-ai/ghqc.a2ai.git​`

<img width="786" alt="Screenshot 2024-11-07 at 2 35 55 PM" src="https://github.com/user-attachments/assets/c83894ca-05a9-4205-976d-9cdc8fcf5d6a">

Step 4: Click "Enter"

<img width="781" alt="Screenshot 2024-11-07 at 2 36 29 PM" src="https://github.com/user-attachments/assets/6dc0bd87-3f92-411b-9f66-9d58c7f02308">

Step 5: Type "y"
 
<img width="726" alt="Screenshot 2024-11-07 at 2 37 39 PM" src="https://github.com/user-attachments/assets/256040f5-ecf0-4532-9036-6d9cec1e57e1">

Step 6: Type "1"

<img width="724" alt="Screenshot 2024-11-07 at 2 38 17 PM" src="https://github.com/user-attachments/assets/35b0090a-2a96-486d-98e4-9b36ddec39a4">

Step 7: Click "Enter"

<img width="562" alt="Screenshot 2024-11-07 at 2 38 36 PM" src="https://github.com/user-attachments/assets/3f3d2bb4-ca1b-4398-8b4c-c238a87fc9cf">

Step 7: Install ghqc.app
```
withr::with_options(list(repos = "https://a2-ai.r-universe.dev"), pak::pkg_install("ghqc.app", lib = ghqc::ghqc_libpath()))
```


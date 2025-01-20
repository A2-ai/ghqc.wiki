1. Install ghqc from r-universe into your R project
```
options(repos = c(runiverse = "https://a2-ai.r-universe.dev", getOption("repos")))
install.packages("ghqc")
```

2a. Run `ghqc::setup_ghqc()`

The first prompt will ask for the url to your configuration repo. This is where custom configuration options like your organization's checklists are stored. 

<img width="370" alt="Screenshot 2025-01-20 at 2 18 43 PM" src="https://github.com/user-attachments/assets/15b469a2-3ac1-434d-9e2c-1e1e1dc1782c" />

To get started using an example configuration repo, input:
```
https://github.com/A2-ai/ghqc.example_config_repo.git
```
2b. Input the path to download the custom configuration repository.

To download to the default location, input `y`.

Else, input `N` to specify the path.

<img width="851" alt="Screenshot 2025-01-20 at 2 24 27 PM" src="https://github.com/user-attachments/assets/2d1d4d5b-0387-496c-8b8b-994263187037" />

2c. You may be prompted to install `gert`. Input `y` to install.

<img width="659" alt="Screenshot 2025-01-20 at 2 54 13 PM" src="https://github.com/user-attachments/assets/17a05505-0984-48de-9121-93d6121153bc" />


2d. For initial setup, clone the repository locally by inputting `y`.

<img width="756" alt="Screenshot 2025-01-20 at 2 28 58 PM" src="https://github.com/user-attachments/assets/31e830ef-ac1d-4c91-a17d-70acc33fe8bb" />

<img width="885" alt="Screenshot 2025-01-20 at 2 39 25 PM" src="https://github.com/user-attachments/assets/952e5487-026e-480f-9330-88797c49c7d8" />


2e. Specify the location from which to retrieve ghqc.app package dependencies.

If a previously installed package library doesn't exist locally, input `1` to install from Posit Package Manager.

<img width="860" alt="Screenshot 2025-01-20 at 2 32 38 PM" src="https://github.com/user-attachments/assets/3342cdeb-ca3e-41d4-8615-873ecdce71a0" />

2f. You may be prompted to install `pak`.

To install `pak`, input `y`.

Else, input `N`.

<img width="459" alt="Screenshot 2025-01-20 at 2 56 02 PM" src="https://github.com/user-attachments/assets/7df1649f-8eea-4f4e-a5cf-294a47582650" />



2f. Specify the path in which to install ghqc.app package dependencies.

For the default path, input `y`.

Else, input `N` to specify the path.

<img width="857" alt="Screenshot 2025-01-20 at 2 41 43 PM" src="https://github.com/user-attachments/assets/e9d7ebe1-2471-42cb-9e65-458309675175" />


2g. For initial setup, input `y` to install ghqc.app package dependencies.

<img width="859" alt="Screenshot 2025-01-20 at 2 36 23 PM" src="https://github.com/user-attachments/assets/efd89d3b-b01f-4e8e-ac01-edcd4186d361" />

<img width="878" alt="Screenshot 2025-01-20 at 2 44 47 PM" src="https://github.com/user-attachments/assets/c83c1663-a3e6-4f14-bd65-3b6171d5e793" />


3. Install ghqc.app
```
withr::with_options(list(repos = "https://a2-ai.r-universe.dev"), pak::pkg_install("ghqc.app", lib = ghqc::ghqc_libpath()))
```

<img width="879" alt="Screenshot 2025-01-20 at 2 43 31 PM" src="https://github.com/user-attachments/assets/6b8f67f8-99a2-4cd2-9337-c8cd09ec98fc" />


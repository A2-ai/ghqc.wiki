### 1. Install ghqc from r-universe into your R project
```
options(repos = c(runiverse = "https://a2-ai.r-universe.dev", getOption("repos")))
install.packages("ghqc")
```

### 2. Run `ghqc::setup_ghqc()`

The first prompt will ask for the url to your configuration repo. This is where custom configuration options like your organization's checklists are stored. 

<img width="370" alt="Screenshot 2025-01-20 at 2 18 43 PM" src="https://github.com/user-attachments/assets/15b469a2-3ac1-434d-9e2c-1e1e1dc1782c" />

To get started using an example configuration repo, input:
```
https://github.com/A2-ai/ghqc.example_config_repo.git
```

### 3. You may be prompted to install `gert`. Input `y` to install.

<img width="659" alt="Screenshot 2025-01-20 at 2 54 13 PM" src="https://github.com/user-attachments/assets/17a05505-0984-48de-9121-93d6121153bc" />

### 4. Input the path to download the custom configuration repository.

To download to the default location, input `y`.

Else, input `N` to specify the path.

<img width="731" alt="Screenshot 2025-01-20 at 3 00 58 PM" src="https://github.com/user-attachments/assets/f6192326-3197-4818-8aa1-ccdb3cd8e39c" />


### 5. For initial setup, clone the repository locally by inputting `y`.

<img width="880" alt="Screenshot 2025-01-20 at 3 02 57 PM" src="https://github.com/user-attachments/assets/ec9a429e-2680-444f-b62d-81a564c0a16a" />


### 6. Specify the location from which to retrieve ghqc.app package dependencies.

If a previously installed package library doesn't exist locally, input `1` to install from Posit Package Manager.

<img width="860" alt="Screenshot 2025-01-20 at 2 32 38 PM" src="https://github.com/user-attachments/assets/3342cdeb-ca3e-41d4-8615-873ecdce71a0" />

### 7. You may be prompted to install `pak`.

To install `pak`, input `y`.

Else, input `N`.

<img width="459" alt="Screenshot 2025-01-20 at 2 56 02 PM" src="https://github.com/user-attachments/assets/7df1649f-8eea-4f4e-a5cf-294a47582650" />



### 8. Specify the path in which to install ghqc.app package dependencies.

For the default path, input `y`.

Else, input `N` to specify the path.

<img width="839" alt="Screenshot 2025-01-20 at 3 04 12 PM" src="https://github.com/user-attachments/assets/17f5e854-f5af-41a5-9509-a196c4970f5b" />


### 9. For initial setup, input `y` to install ghqc.app package dependencies.

<img width="859" alt="Screenshot 2025-01-20 at 2 36 23 PM" src="https://github.com/user-attachments/assets/efd89d3b-b01f-4e8e-ac01-edcd4186d361" />

<img width="878" alt="Screenshot 2025-01-20 at 2 44 47 PM" src="https://github.com/user-attachments/assets/c83c1663-a3e6-4f14-bd65-3b6171d5e793" />



### 10. Install ghqc.app
```
withr::with_options(list(repos = "https://a2-ai.r-universe.dev"), pak::pkg_install("ghqc.app", lib = ghqc::ghqc_libpath()))
```

<img width="879" alt="Screenshot 2025-01-20 at 2 43 31 PM" src="https://github.com/user-attachments/assets/6b8f67f8-99a2-4cd2-9337-c8cd09ec98fc" />

### 11. Check that apps are runnable

Run the assign app to ensure apps are runnable.
```
ghqc::ghqc_assign_app()
```

> Note: If git credentials aren't set, set them with `gitcreds::gitcreds_set`.
<img width="2752" height="1536" alt="Current_Infograph" src="https://github.com/user-attachments/assets/297d845c-6da9-4b07-b319-69b52e190066" />

<p align="center">
  <a href="https://drive.google.com/file/d/1c9yp58EAxYIdmilzdisG_Sj0-2kK8i_M/view?usp=drive_link">
    <img src="https://img.shields.io/badge/PROJECT_VIDEO-WATCH_NOW-E53935?style=for-the-badge&logo=youtube&logoColor=white&labelColor=1F2328" alt="Watch the Project Video" height="56" />
  </a>
</p>


# Beverage Line Downtime Analysis

**Program:** Digital Egypt Pioneers Initiative (DEPI)
**Track:** Junior Data Analysis  
**Instructor:** Amir Ahmed Shehata

## Project Overview
This project investigates production delays in a bottling facility where batches frequently exceed target runtimes. Baseline cycle times are 60 minutes for 600 ml bottles and 98 minutes for 2-liter bottles. Using a Power BI dashboard, the analysis tracks 12 downtime categories to isolate mechanical failures from operator errors and guide daily batch scheduling.

## Team Members & Their Roles
| Name | Project Role |
| :--- | :--- |
| **Talha Wessam Mahmoud** | Project Coordination & Business Analysis |
| **Mohamed Refat Mohamed Elamary** | Data Cleaning & Modeling |
| **Omar Ahmed Mostafa Fakhry** | DAX Calculations |
| **Marwa Ahmed Abdelaziz Mohamed** | Dashboard Design |
| **Mariam Mohamed Abdulrashid Abdulhamid** | Dashboard Design |
| **Hager Osama Marzouk** | Documentation & Presentation |

## Work Plan
The project follows a four-week schedule:
* **Week 1: Data Cleaning and Preprocessing**
  * Clean raw batch logs and compute actual run durations, including runs that cross midnight.
  * Reshape the 12 downtime factor columns into a normalized format suitable for Power BI relationships.
  * Build a Star Schema linking the batch records to product and downtime factor lookup tables.
  * *Deliverable:* Cleaned data model and documented Power Query steps.
* **Week 2: Analysis Questions Phase**
  * Formulate specific operational questions about failure rates, line bottlenecks, and operator error frequencies.
  * Compare actual batch completion times to the baseline targets.
  * *Deliverable:* Written analytical framework and business questions.
* **Week 3: Dashboard Phase**
  * Write DAX measures for line utilization, downtime shares, normalized operator rates, and next-day capacity forecasts.
  * Build a 4-page Power BI report covering line overview, downtime causes, operators and products, and next-day forecasts.
  * *Deliverable:* Completed `.pbix` dashboard file.
* **Week 4: Final Presentation**
  * Assemble project findings, practical maintenance observations, and visual summaries into a slide deck.
  * *Deliverable:* Final report and presentation deck.

## KPIs
* **Line Utilization & Downtime Rate:** Share of total line time spent bottling versus stopped.
* **Lost Batch Capacity:** Equivalent standard batches lost to downtime and the share of batches hit by stops.
* **Operator vs. Non-Operator Split:** Share of downtime caused by operator error versus equipment, supply, and other stops.
* **Stop Frequency & Average Duration:** How often each downtime factor occurs and how long each stop lasts.
* **Operator Error Rate:** Operator-caused downtime per productive hour to compare operators across different workloads.
* **Next-Day Batch Capacity:** Expected downtime and completed batches for planned shift hours, plus extra batches gained if downtime drops.

## Project Files
| Resource | Details |
| :--- | :--- |
| [Original Dataset](https://docs.google.com/spreadsheets/d/1vMn7fnoOOgRVKfxzh4CdjM9OyK8ucQRr/edit?usp=sharing&ouid=108723738870898957321&rtpof=true&sd=true) | Production & downtime logs (`.xlsx`) |
| [Cleaning & Modeling Documentation](https://drive.google.com/file/d/1hWw6j58ALkrbdq8r21LBNeE6EHhhZyW2/view?usp=sharing) | Power Query steps and data modeling (`.pdf`) |
| [Business Analysis Questions](https://drive.google.com/file/d/1AhNVVFIZDFbtkBJPBGQ-dhVn5wrqayMX/view?usp=drive_link) | 10 analytical questions (`.pdf`) |
| [Power BI Dashboard](https://drive.google.com/file/d/1GXvakc7QJ07fZXKJPmV3_M2YBDx_J73e/view?usp=sharing) | 4-page interactive report (`.pbix`) |
| [Presentation](https://canva.link/jlp8eudj5245cup), [Drive](https://docs.google.com/presentation/d/1aiS7hbD37O7h67WD_lI6BKi_xXu2dtmx/edit?usp=sharing&ouid=108723738870898957321&rtpof=true&sd=true) | Final Presentation |

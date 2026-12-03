# Netflix Recommendation System

Netflix ke data se movies aur TV shows ko alag-alag groups (clusters) me baantne ka project hai. Isse similar type ke content ko ek saath dekh sakte hai, jisse recommendation dena aasan ho jata hai.

## Dataset
- File: netflix_titles.csv
- Total Rows: 7787
- Columns: show_id, type, title, director, cast, country, date_added, release_year, rating, duration, listed_in, description

## Kya Kiya Hai?
1. Data Cleaning - missing values ko handle kiya
2. Data Visualization - Movies vs TV Shows, Top Countries, Ratings ka graph banaya
3. Text Cleaning - description ko clean kiya
4. TF-IDF Vectorization - text ko numbers me convert kiya
5. K-Means Clustering - similar content ko ek cluster me rakha
6. Recommendation - Ek show ke jaisa dusra show suggest kiya

## Libraries Used
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

## Kaise Chalaye?
1. Repo kholo
2. Netflix_clustring_project.ipynb pe click karo
3. Upar Open in Colab dabao
4. Colab me Run All dabao

## Result
Similar genre, description aur type wale shows ek hi cluster me aaye, jisse user ko uski pasand ke hisaab se naye shows suggest kiye ja sakte hai.

Made by Manyata

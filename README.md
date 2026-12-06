# Traffic Congestion Predictor

<img src="project-motion.gif" width="920" alt="Vehicles travel through a street grid." />

Traffic Congestion Predictor compares two ways to drive between points in Mumbai. The routing service returns a fastest-route candidate and a shortest-distance candidate. The app then estimates congestion and travel time for each, so a reader can see when a shorter trip might still take longer.

Our Otaku Club team built this prototype for the department fest hackathon and won first place.

## Compare two routes

<img src="workflow.gif" width="920" alt="Traffic Congestion Predictor workflow: Choose trip, then Get routes, then Predict, then Compare." />

| Part of the app | What it contributes |
| --- | --- |
| Route lookup | OpenRouteService supplies driving routes and baseline journey information. |
| Prediction | Two scikit-learn random forest regressors estimate travel time and congestion using the project's datasets. The workflow combines route information with weather and time-of-day context. |
| Map and comparison | Streamlit presents the results, with Folium maps for exploring the routes. Compare distance, predicted time and congestion before choosing a route. |

## Run the prototype

1. Download the [application archive](traffic-app-main.zip) and extract it.
2. Open a terminal in the extracted `traffic-app-main` folder beside `app.py`. Keep `traffic_dataset.csv` and `cleaned_expanded_dataset (1).csv` there with their original filenames.
3. Install the dependencies and launch Streamlit.

```sh
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

Live routing and weather require working service credentials. Check the configuration in the extracted app and use your own credentials locally. The displayed travel times are model estimates for the Mumbai prototype.

## Project team

This project was built by a team of five.

| Contributor | Profile |
| --- | --- |
| Aayush Borkar | Team member |
| Aditya Mestry | Team member |
| Jay Sharma | Team member |
| Zameer Shaikh | Team member, [GitHub](https://github.com/Zameer17), [LinkedIn](https://www.linkedin.com/in/zameer-shaikh-1a9482345) |
| Rohit Vishwakarma | Team member, [GitHub](https://github.com/ATOMIC7878), [LinkedIn](https://www.linkedin.com/in/rohit-vishwakarma-207476345/) |

[Related project documentation](https://github.com/Zameer17/traffic-app)

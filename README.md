# Weather-App
A simple weather forecasting application that leverage an external API to fetch and display weather data based on user location
// Fetching weather data using React and Axios

import React, { useState, useEffect } from 'react';
import axios from 'axios';

const Weather = () => {
    const [weather, setWeather] = useState(null);

    useEffect(() => {
        const fetchWeather = () => {
            axios.get(`https://api.openweathermap.org/data/2.5/weather?q=London&appid=YOUR_API_KEY`)
                .then(response => {
                    setWeather(response.data);
                });
        };
        fetchWeather();
    }, []);

    return (
        <div>
            {weather ? <h2>Temperature: {Math.round(weather.main.temp - 273.15)}°C</h2> : <p>Loading...</p>}
        </div>
    );
};

export default Weather;

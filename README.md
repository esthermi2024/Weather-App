# Weather-App
A simple weather forecasting application that leverage an external API to fetch and display weather data based on user location.

import React, { useState, useEffect } from 'react';
import axios from 'axios';

const Weather = () => {
    const [weather, setWeather] = useState(null);

    useEffect(() => {
        axios.get('https://api.openweathermap.org/data/2.5/weather?q=London&appid=YOUR_API_KEY')
            .then(response => {
                setWeather(response.data);
            });
    }, []);

    return (
        <div>
            {weather && <h2>Temperature: {weather.main.temp}°C</h2>}
        </div>
    );
};

export default Weather;

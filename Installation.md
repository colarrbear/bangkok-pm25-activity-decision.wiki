### 1. Clone the repository:

```https://github.com/colarrbear/bangkok-pm25-activity-decision.git```

### 2. Create a virtual environment:

Windows:

```python -m venv env```

```.\env\Scripts\activate```

macOS:

``` python3 -m venv env```

``` source env/bin/activate```

### 3. Install required libraries:

```pip install -r requirements.txt```

### 4.  Running the application:

``` python app.py```

### 5. Configuration:
Create a config.py  (see the example of config.py in config.py.example)

### 6. [to see the visualiztion, 
please run both ```python app.py```  and ```openapi-to-graphql --cors openapi/pm25_act_decision.yaml``` together, 
then click at html directory > x.html (select in your own choice) then select any browser to see the visualization]

### 7. 

### To see Endpoint:

http://127.0.0.1:8080/PMDecision/ui/#/

### To see graph:

- http://localhost:63343/bangkok-pm25-activity-decision/html/aqi_and_decision.html
- http://localhost:63343/bangkok-pm25-activity-decision/html/aqi_trends.html
# python-cities-project
python-Cities-project

cities = {
    'tokoyo':{
        'country': 'japan',
        'population': '14 million',
        'fact': 'It is the most populous metropolitan in the world.',
    },
'paris':{
    'country': 'france',
    'population': '2.1 million',
    'fact': 'It is known as the "City of Light" (La ville Lumiere).',
},
'cairo': {
    'country': 'egypt',
    'population': '10 million',
    'fact': 'The nearby Giza plateu features the Great Pyramids.',
},
}
for city, info in cities.items():
    print(f"\nCity: {cities.items}")
    print(f"-Country: {info['country'].title()}")
    print(f"-populatin: {info['population']}")
    print(f"-Fact: {info['fact']}")

cities_extended = {
    'tokyo':{
        'country': 'japan',
        'population': '14 million',
        'currency': 'Jpanese Yen  (¥)',
        'language': 'Japanese',
        'fact': 'It features the \n world\'s busiest pedestrian crossing.',
    },
    'paris':{
        'country': 'france',
        'population': '2.1 million',
        'currency': 'Euro (€)',
        'language': 'French',
        'fact': 'The Eiffel Tower can grow taller during \n the summer due to thermal expansion.',
    },
    'new york': {
        'country': 'United States',
        'population': '8.3 million',
        'currency': 'Us Dollar ($)',
        'language': 'English',
        'fact': 'The subway system has \n472 stations, the most in the world.',
    }
}

for city, info in cities_extended.items():
    print(f"\nCity: {city.title()}")
    print(f" Country: {info['country']}")
    print(f" Population: {info['population']}")
    print(f" Currency: {info['currency']}")
    print(f" Language: {info['language']}")
    print(f" Fun Fact: {info['fact']}")

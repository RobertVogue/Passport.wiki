### Brief explanation of what the app is and does
Passports Global is a web application where users can go to keep track of all of their global travels. 

### How to start a development environment


### Technologies used
* JavaScript
* Pug
* CSS
* Heroku

### Link to live site
https://passport-global.herokuapp.com/

### Link to Wiki docs
https://github.com/RobertVogue/Passport/wiki

### Discussion of two features that show off the team's technical abilities
1. Create a stamp feature
2. Queries

### Discussion of both challenges faced and the way the team solved them
Challenges

### Code snippets to highlight the best code
* Routes logic to get top 3 countries that people want to visit 
```js
router.get('/', csrfProtection, asyncHandler(async (req, res) => {
  const wantToVisit = await topWantToVisit();
  const visited = await topVisited();
  const nearby = await topNearBy();
  res.render('index', { csrfToken: req.csrfToken(), wantToVisit, visited, nearby });
}));

const topNearBy = async () => {
  const topCountries = await Stamp.findAll({
    where: { rating: 5 },
    include: [{
      model: Passport,
      where: { passport_status: "Near By" },
    },
    {
      model: Country
    }
    ],
  });
  const countryObj = {};

  const countryNames = topCountries.map(data => {
    return data.Country.dataValues.name
  });

  countryNames.forEach(country => {
    if (countryObj[country]) {
      countryObj[country]++;
    } else {
      countryObj[country] = 1;
    };
  });

  let countriesArr = Object.entries(countryObj).sort((a, b) => b[1] - a[1]).map(el => el[0])
  return countriesArr.splice(0, 10);
}
```

* WHAT DOES THIS CODE DO?
```js
RAYMOND, PUT YOUR AWESOME CODE SNIPPET HERE
```

* WHAT DOES THIS CODE DO?
```js
VEER'S CODE
```

* WHAT DOES THIS CODE DO?
```js
BO'S CODE
```
# Navigation Widget

This widget is responsible for all the navigation on pages. 
It's the upper bar, but also the side bar. 

## Components 

### Title

A title for the page and a link to the main page 

### Notifications 

Two sets of notifications / currently hardcoded 

### SearchBar

Disabled and hidden (but present in spirit ! =) )

### Menu 

Menu to access different main pages of the application.

# Data 


This widget accept data in this format : 

```javascript

var sideNavData = [
    {title: "Accueil", icon: "fa-dashboard", path: "/", childs: []},
    {
        title: "Jobs", icon: "fa-wrench", path: "#",
        childs: [
            {title: "Voir les jobs", icon: "fa-tasks", path: "/job/list"},
            {title: "Creer un job", icon: "fa-plus", path: "/job/create"},
            {title: "Lancer un job", icon: "fa-play", path: "/job/launch"}
        ]
    },
    {
        title: "Serveurs", icon: "fa-wrench", path: "#",
        childs: [
            {title: "Voir les serveurs", icon: "fa-tasks", path: "/server/list"},
            {title: "Creer un serveur", icon: "fa-plus", path: "/server/create"},
            {title: "Lancer un serveur", icon: "fa-play", path: "/server/launch"}
        ]
    },
    {
        title: "Developpement purpose", icon: "fa-linux", path: "#",
        childs: [
            {title: "Login page", icon: "fa-users", path: "/login"},
            {title: "Registration page", icon: "fa-users", path: "/register"},
            {title: "Forgotten password page", icon: "fa-users", path: "/restore"},
            {title: "Switch to admin view", icon: "fa-users", path: "/admin/home"},
            {title: "Switch to user view", icon: "fa-users", path: "/user/home"}
        ]
    }
];


```




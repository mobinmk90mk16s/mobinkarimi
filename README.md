<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&duration=2500&pause=1000&color=38BDF8&center=true&vCenter=true&width=650&lines=Hello+There!+%F0%9F%91%8B;I'm+Mobin+Karimi;Backend+Developer;PHP+%26+Laravel+Developer;Building+Powerful+Web+Applications" />
</p>

<p align="center">
  Backend Developer passionate about building reliable and scalable web applications.
</p>

پ---
---

<?php

namespace App\Developers;

class MobinKarimi
{
    public string $name = "Mobin Karimi";

    public string $role = "Backend Developer";

    public array $skills = [
        "PHP",
        "Laravel",
        "Laravel Blade",
        "MySQL",
        "REST API",
        "JavaScript",
        "React.js",
    ];

    public array $currentFocus = [
        "Building Laravel Applications",
        "RESTful API Development",
        "Database Design",
        "Clean Code & MVC Architecture",
    ];

    public function motto(): string
    {
        return "Turning Ideas Into Code.";
    }
}

$mobin = new MobinKarimi();

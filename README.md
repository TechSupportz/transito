[<img width="1200" alt="Transito" src="https://github.com/user-attachments/assets/f34b4d0e-964c-4d95-a882-d993bb7544f2" />](https://transito.tnitish.com)

## Transito: The last bus timing app you'll ever need

Transito shows you when the next bus is arriving in Singapore. Save the stops you use every day and pick the services you take. The next time you open the app, their timings are right on the home screen.

[App Store](https://apps.apple.com/sg/app/transito-sg-bus-timings/id6464025035) · [Google Play](https://play.google.com/store/apps/details?id=com.tnitish.transito) · [Website](https://transito.tnitish.com/)

### Features

- **Favourites** let you rename stops to something you'll recognise, like “Home” or “Opposite school”.
- **Nearby stops** show you how far away each stop is and which buses are arriving soon.
- **NUS shuttle timings** let you check when the next shuttle is due on campus.

Public bus timings come from [LTA DataMall](https://datamall.lta.gov.sg/content/datamall/en.html).

## Repositories

| Project | What it does |
| --- | --- |
| [App](./transito_flutter) | The iOS and Android app |
| [Server](./transito-server) | Provides arrival times, nearby stops and search results |
| [MRT data](./transito-mrt-data) | Generates light and dark versions of the MRT map |
| [Website](./transito-landing) | The Transito website and download links |

Clone all four repositories together with Git submodules.

```sh
git clone --recurse-submodules https://github.com/TechSupportz/transito.git
cd transito
```

After pulling changes, run `git submodule update --init --recursive` to check out the commits pinned by this repository.

# Setup

Documentation :-

* Notifications - https://laravel.com/docs/11.x/notifications
* Broadcasting - https://laravel.com/docs/11.x/broadcasting

```php
php artisan make:notifications-table
php artisan migrate
```

Ensure that your queue worker is set up and running. It currently runs on the default queue. 

To view mails, I am personally using mailtrap. Set that up in your .env file :-

```
MAIL_MAILER=smtp
MAIL_HOST=sandbox.smtp.mailtrap.io
MAIL_PORT=2525
MAIL_USERNAME={your provided username}
MAIL_PASSWORD={your provided password}
```

To broadcast notifications to the user so they can view it in real-time, I used Laravel Reverb

Setup :-

```
php artisan install:broadcasting
```

The .env file :-

```
REVERB_CLIENT_HOST=127.0.0.1
REVERB_CLIENT_PORT=8080
REVERB_CLIENT_SCHEME=http
REVERB_CLIENT_KEY=your_app_key

REVERB_APP_ID={randomly generated - numbers only - 6 digits}
REVERB_APP_KEY={randomly generated - lowercase alphanumeric - 20 chars}
REVERB_APP_SECRET={randomly generated - lowercase alphanumeric - 20 chars}
REVERB_HOST="localhost"
REVERB_PORT=8080
REVERB_SCHEME=http

VITE_REVERB_APP_KEY="${REVERB_APP_KEY}"
VITE_REVERB_HOST="${REVERB_HOST}"
VITE_REVERB_PORT="${REVERB_PORT}"
VITE_REVERB_SCHEME="${REVERB_SCHEME}"
```

I am not exactly sure what part of this is confidential yet, but I believe it can just be randomly generated. 

Related files and code :-

In Laravel :-

* Config files :- config/broadcasting.php, config/reverb.php
* Where websocket channels are created or declared :- routes/channels.php

In Javascript :-

* In global.d.ts :-

```js
import { PageProps as InertiaPageProps } from '@inertiajs/core';
import { AxiosInstance } from 'axios';
import Echo from 'laravel-echo'; // define the type of Echo
import Pusher from 'pusher-js'; // define the type of Pusher
import { route as ziggyRoute } from 'ziggy-js';
import { PageProps as AppPageProps } from './';

declare global {
    interface Window {
        axios: AxiosInstance;
        Echo: Echo; // define the type of Echo
        Pusher: typeof Pusher; // define the type of Pusher
    }

    /* eslint-disable no-var */
    var route: typeof ziggyRoute;
}

declare module '@inertiajs/core' {
    interface PageProps extends InertiaPageProps, AppPageProps {}
}

```

In React :-

resources\js\Layouts\components\notifications\store\notifications.ts has this code as part of the notification store which connects to the channel :-

```js
 subscribeToNotifications: (userId: number) => {
        const channel = window.Echo.private(`App.Models.User.${userId}`);
        channel.notification((notification: Notification) => {
            set((state) => ({
                notifications: [notification, ...state.notifications].slice(
                    0,
                    5,
                ),
                allNotifications: [notification, ...state.allNotifications],
            }));
        });
        return () => channel.stopListening('notification');
    },
```

The rest of the zustand store contains the functionality necessary to retrieve and display the notifications, as well as the functionality to mark notifications as read. 

FAQ :-

**When are notifications marked as read?**

Notifications are marked as red when the user clicks the Mark All As Read button in the Notifications page or the user clicks the notification either in the NotificationBellDropdown or on a single card in the Notifications page.

**Where is the logic for the notifications functionality?**

It is in resources\js\Layouts\components\notifications\store\notifications.ts 

**How is the rendering for the notifications handled?**

Whenever the user clicks on a notification or clicks on the 'mark all as read' button, it sends a request to the NotificationController.php, which returns a JSON response with a success message, which the Zustand functionality handles.

If the user clicks on an unread notification, then it simply immediately sends the POST request to mark the notification as read, as well as updates both notification arrays to mark it as read.

If the user is on the notifications page and clicks the 'mark all as read' button, then it sends a POST request to the NotificationController.php and marks all unread notifications as read and also reloads the page with new notifications along with a boolean value that tells the front-end if it should display the mark all as read button or not.
# Opting into Analytics
Analytics & tracking are opt-in features due to privacy concerns. We as a vendor do not enable this feature out of the box. 

## Enable tracking
To enable tracking, visit Violet Rails Admin - Web Settings and mark the tracking checkbox: 
![Screenshot from 2022-06-01 17-18-23](https://user-images.githubusercontent.com/35935196/171503544-8699785e-131d-4fae-9b99-df82a402de77.png)

## Select a data retention policy
Before opting into analytics its advisable to choose a data retention policy (for GDPR compliance for example) by navigating to Violet Rails Admin - Web Settings and selecting how often you want the system to purge analytics related data: 
![Screenshot from 2022-06-01 17-15-54](https://user-images.githubusercontent.com/35935196/171503193-008a84e3-c777-41ce-8486-09b30779c65f.png)


# Analytics
Violet Rails bundles the definitive & battle-tested :tm:  first-party tracking gem for Rails: https://github.com/ankane/ahoy and integrates its tracking capabilities with your business application seamlessly. In addition to tracking, Violet also provides various dynamically generated dashboards for gleaning insights into your website analytics and business logic. 

## trackable events

1. Section Views - when visitors read parts of the page
2. Video watch time - find out how long someone watched a video before they bounced
3. Clicks - find out which parts of your website and app attract attention
4. Form submissions - find out how often people submit information and payments
5. Any other event - see developer docs for custom events

## Tracking form submissions

``` ruby
{{ cms:helper render_form, 1, { data: { violet-track-form-submit: true, violet-event-name: 'contact_form_submit', violet-event-label: 'Contact form Submission' } } }}
```

## Tracking Clicks

To track clicks/touches on any DOM element. Append the following data attributes

* `data-violet-track-click="true"` -> this tells Violet to track clicks 
* `data-violet-event-name="your-dasherized-unique-identifier-here"` -> this tells Violet which event to track clicks under
* `data-violet-event-label="your human friendly label here"` -> this sets the label of the event

## Tracking video watch time 

``` javascript
    // Usage:
    // <video data-violet-track-video-view="true" data-violet-resource-id="<%= resource.id %>" data-violet-event-name="intro_video_watch" data-violet-event-label="Intro Video" width="500px"  controls>
    //   <source src="<%= resource.props['demo'].file_url %>" type="video/mp4">
    // </video>
```

## Visual analytics 

### First time and recurring visit tracking and visualization 
* see visit tracking segmented by time period and page
* see trends compared to the previous period  
* see complete event list per visit and visitor
<img width="1728" alt="Screen Shot 2023-03-16 at 12 28 56 PM" src="https://user-images.githubusercontent.com/35935196/225690132-e855c63f-3db5-4451-8c52-4271fdee09a6.png">

### Video watch time
* track video watch time reliably, even when the visitor quits the browser 
* see analytics on a per video basis
* see demographics on a per video basis
<img width="1728" alt="Screen Shot 2023-03-16 at 12 29 08 PM" src="https://user-images.githubusercontent.com/35935196/225690408-0a14e4a5-4cbf-44fc-b7dc-149ad754205f.png">

### Section Views and Form Submissions 
* track which sections are being viewed and how often
* track form submissions over periods of time

<img width="1728" alt="Screen Shot 2023-03-16 at 12 30 01 PM" src="https://user-images.githubusercontent.com/35935196/225692022-193980e2-740c-43c5-bc17-f4bde612bbf4.png">



## Numerical analytics

It is able to visualize and query analytics data: 

![Screenshot from 2022-05-28 10-06-23](https://user-images.githubusercontent.com/35935196/170828949-8aaa020e-28fa-49df-9255-f434136c8ef4.png)

## Custom Analytics
and show analytics events grouped by name: 
![Screenshot from 2022-05-28 10-06-40](https://user-images.githubusercontent.com/35935196/170828964-8506ccd7-2614-4b12-9d7c-78eb07c25e60.png)



To track custom events in the CMS, simply call `ahoy` in a script tag or in your javascript 
layout: 

full docs: https://github.com/ankane/ahoy.js
``` javascript
ahoy.track("My second event", {language: "JavaScript"});
```
and it will show up as a custom event
![image](https://user-images.githubusercontent.com/25191509/169423704-d63b9f86-472d-4abb-8421-6c8446e9658c.png)

see demo video here: https://user-images.githubusercontent.com/25191509/169423339-76a21a86-eed8-4999-bce8-28fa48da326f.mp4

All analytics can be queried via GraphQL. See here for usage: https://github.com/restarone/violet_rails/blob/master/test/controllers/graphql_controller_test.rb 

#Reporting
A periodic report delivered to you containing stats from your app.
## Setup
### Recipients
Select the users you want to have access to this feature and make sure Deliver Analytics Report is checked. 
![user-config](https://user-images.githubusercontent.com/35935196/135714210-0c2e2fa7-0b44-476b-b8fb-7c324f4c082b.png)
### Report Frequency
Next select how often you want to see a report by navigating to Admin -> Web Settings. This will send the report periodically to the users you have selected
![subdomain-config](https://user-images.githubusercontent.com/35935196/135714231-e682ee63-064b-4554-8e8d-d39f1dea8b3f.png)

# Visitor analytics on Nikean website

You can define and track custom events such as when someone visits a page or clicks a button with [ahoy.js](https://github.com/ankane/ahoy.js/).

Call `ahoy.track` to track an event. To register a single occurrence of an event, you can save an object containing information related to analytics and visitor events to session storage.

To detect when someone visits a section on a page, you can use the [Intersection Observer API](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API).

## Example

```html
<main>
  <section>
    <h1>Tell Your Psychedelic Story</h1>
    <button data-analytics-id="hero-section-story-button">CTA</button>
  </section>
  <section data-analytics-id="share-story">
    <h2>Share Your Psychedelic Story</h2>
    <button data-analytics-id="share-story-section-story-button">CTA</button>
  </section>
  <section data-analytics-id="join-story-project">
    <h2>Join The Psychedelic Storytelling Project</h2>
    <button data-analytics-id="join-story-project-section-story-button">CTA</button>
  </section>
  <section data-analytics-id="quotes">
    <!-- content here -->
  </section>
</main>
<script>
  function initAnalytics() {
    const analyticsBrowserStorageKey = "nikeanLandingAnalytics";
		const sectionsViewedMap = {
      "share-story": false,
      "join-story-project": false,
      quotes: false,
      partners: false,
    }
    const landingAnalytics = JSON.parse(
      sessionStorage.getItem(analyticsBrowserStorageKey)
    );
    if (!landingAnalytics) {
      const value = {
        analyticsHaveBeenAdded: false,
        sectionsViewedMap
      };
      sessionStorage.setItem(analyticsBrowserStorageKey, JSON.stringify(value));
    }

    const analyticsHaveBeenAdded = landingAnalytics?.["analyticsHaveBeenAdded"];
    if (!analyticsHaveBeenAdded) addAnalytics();

    setUpObserversForTrackingSectionViews();

    function setUpObserversForTrackingSectionViews() {
      trackSectionViews(
        document.querySelector("[data-analytics-id='share-story']")
      );
      trackSectionViews(
        document.querySelector("[data-analytics-id='join-story-project']")
      );
      trackSectionViews(document.querySelector("[data-analytics-id='quotes']"));
      trackSectionViews(
        document.querySelector("[data-analytics-id='partners']")
      );

      function trackSectionViews(target) {
        const sectionName = target.dataset.analyticsId;
        const observerOptions = {
          root: null,
          threshold: 0.75,
        };

        const observer = new IntersectionObserver((entries) => {
          const landingAnalytics = JSON.parse(
            sessionStorage.getItem(analyticsBrowserStorageKey)
          );
          const entry = entries[0];
          const targetHasBeenViewed =
            landingAnalytics.sectionsViewedMap[sectionName];
          if (entry.isIntersecting && !targetHasBeenViewed) {
            ahoy.track(`web/root/view-section-${sectionName}`, {
              language: "JavaScript",
            });
            landingAnalytics.sectionsViewedMap[sectionName] = true;
            sessionStorage.setItem(
              analyticsBrowserStorageKey,
              JSON.stringify(landingAnalytics)
            );
          }
        }, observerOptions);

        observer.observe(target);
      }
    }

    function addAnalytics() {
      ahoy.track("web/root/landing-page-visited", {
        language: "JavaScript",
      });
      trackStoryBtnClicks();

      function trackStoryBtnClicks() {
        document.addEventListener("click", function (e) {
          if (e.target.classList.contains("cta")) {
            ahoy.track(`web/root/${e.target.dataset.analyticsId}-clicked`, {
              language: "JavaScript",
            });
          }
        });
      }

      const value = {
        analyticsHaveBeenAdded: true,
				sectionsViewedMap
      };
      sessionStorage.setItem(analyticsBrowserStorageKey, JSON.stringify(value));
    }
  }
</script>
```

## Event naming convention

- names for events on the website level should have this structure -> `web/<page-name>/<event-name>`
  - e.g. an event for tracking landing page visits can have a name like `web/root/landing-page-visited`
- names for events on the API level should have this structure -> `API/<API-namespace-name>/<event-name>`
  - e.g. an event for tracking when someone views a form associated with `blog` API namespace can have a name like `API/blog/form-viewed`
- during testing, all event names should be postfixed with `-test`
  - e.g. `web/root/landing-page-visited-test`

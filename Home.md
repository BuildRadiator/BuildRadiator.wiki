Using 'Build Radiator' requires you to: 

1. first [create a radiator](Creating-a-radiator) for your CI job.

2. Next you have to configure your CI so that [build status changes can be pushed published](Updating-build-step-changes-from-CI) (to `BuildRadiator.org`).

3. Then you will want to view that radiator in a browser. Construct the URL by hand 'https://buildradiator.org/r#' + the radiator code from the create step + '/' + A_title_to_show_above_the_builds. Here is the one for the demo radiator: https://buildradiator.org/r#ueeusvcipmtsb755uq/Example_Build_Radiator. Note though that as well as title, you might well want to [configure the expanded step names](Setting-the-title-and-expanding-step-codes-in-the-UI) in the URL to the right of the `#` too.

4. Then you need to configure the CI job to [update build step changes](Updating-build-step-changes-from-CI) as they happen.

5. Then mount a [screen of some sort](Consumer-Displays) in the [guest WiFi](Designed-to-use-corporate-guest-WiFi-networks).

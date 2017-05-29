Using 'Build Radiator' requires you to first [create a radiator](Creating-a-radiator) for your CI job.

Next you have to configure your CI so that [build status changes can be pushed published](Updating-build-step-changes-from-CI) (to `BuildRadiator.org`).

Then you will want to view that radiator in a browser. Construct the URL by hand 'https://buildradiator.org/r#' + the radiator code from the create step + '/' + A_title_to_show_above_the_builds. Here is the one for the demo radiator: https://buildradiator.org/r#ueeusvcipmtsb755uq/Example_Build_Radiator

Then you need to configure the CI job to [update build step changes](Updating-build-step-changes-from-CI) as they happen.


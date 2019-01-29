Using our [User Stories](https://github.com/kati16/9to5connect/wiki/User-Stories) we created a User Story Mapping to combine the acceptance criteria named by our potential users with our ideal Customer Journey. Specifically, we want to visualize the process user take along our 9to5connect solution to emphazise the sections, where the acceptance criteria needs to be met. This method is very common in software development and helps understanding and visualizing the product and the process it is supposed to serve.<br>
Our User Story Mapping identifies three different user profiles mentioned in our [personas](https://github.com/kati16/9to5connect/wiki/Persona): the meeting manager/host, the meeting participant, and the intern. Whereas all three have the basic role of a meeting attendee, and the intern gets a special position as an assistant to clarify some workflows.
<br><br>
<img src="https://user-images.githubusercontent.com/43637926/51823332-6a6b9e80-22df-11e9-80ca-d0c393cc4879.PNG" width="275" height="175" />
### User Story Mapping<br>
![MVP](https://user-images.githubusercontent.com/43637926/51823965-45782b00-22e1-11e9-8935-b91019ef8ead.png)
<br>
[Enlarged image](https://user-images.githubusercontent.com/43637926/51823965-45782b00-22e1-11e9-8935-b91019ef8ead.png)


Our User Story Mapping additionally includes two different sections: the MVP and "Undefined".<br>
**MVP** is short for minimum viable product and describes a version of our product that is shipable. Here, shipable is defined for the product to fulfill the minimum acceptance criteria hard- and softwarewise. <br>
**Unscheduled** contains a variety of different features which potentially enhace our product and may be developed in future releases.<br>

### Decision for the MVP
When defining the specifications for our 9to5connect table, it was important to seperate them whether they will be part of the MVP or not. The prime decision criteria was, whether the individual specification is needed to fulfill the acceptance criteria to satisfy the customer needs defined in the [User Stories](https://github.com/kati16/9to5connect/wiki/User-Stories). Therefore the following functions will be evaluated in future releases:
* **automatic meeting start (timeframe)**: the MVP solution requires someone to officially start the meeting and the 9to5connect table. An automated beginning requires various indicators, such as a timeframe, where the meeting was originally scheduled and raises many questions that require technical or procedurally solutions, such as should the meeting table start event though the meeting might not take place? What happens if a meeting takes longer and another team's time slot beginns? As the display infront of the meeting manager is part of the solution it is a comparatively small media break which we accept in our MVP prototype
* **links to social media profiles**: adding social media profiles to the company badge might cause data privacy issues and requires a bigger memory of the NFC tag. Therefore, our MVP only accounts the e-mail adress, as this is the primary communication method in a business context
* **automatic meeting start (person-related)**: the issues why this solution is not implemented in our MVP are similar to the automatic meeting start that is defined by a timeframe. As this adaption can be implemented by including further sensors/readers/beacons it is prefered to the time-based one as e.g. the issue of overlapping meetings cannot occur. Yet, it only eliminates a minor media break which we accept in our MVP
* **meeting recording**: recording a meeting is only a further benefit if it comes with an automatic speech-to-text transformation. As automatic meeting summaries are no part of our original business case and are not part of the directly adressed pains by our users, this solution is an add-on function not necessary for our MVP
* **automatic meeting translation**: as the above unscheduled feature, this solution does not adress a direct pain of our customers, and will therefore not be implemented in our MVP
* **real time full information**: with this solution we thought about an 9to5connect meeting application available for every participant that provides a real-time overview on the attendee's contact data. As the overview which is sent after the meeting provides the necessary information to everyone, and this solution requires another functional application for smartphones or similar, it is not part of our MVP
* **integration Skype/video conference**: our solution tackles a pain which primarily exists for offline meetings. Therefore, this solution is not needed in our MVP
* **attach meeting protokoll**: this solution is part of the meeting recording
* **seat tracking entire company**: with this solution we want to over a seating space detection for every employee in the entire company. This is supposed to support finding co-workers in order to ease communication. As this is a solution for a non-meeting context, this is no part of our MVP


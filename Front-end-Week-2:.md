# Chapter 15: Handling Events

**Event Handlers**
De browser geeft aan de code aan als er een event plaatsvindt (een actie van een gebruiker) door middel van registeer functies zoals _handlers_.

``<p>Click this document to activate the handler.</p>``

``<script>``

  ``window.addEventListener("click", () => {``

    ``console.log("You knocked?");``

  ``});``

``</script>``

window vertegenwoordigt het browservenster dat het document bevat,

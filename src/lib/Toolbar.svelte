<script>

</script>


<div class="toolbar">
    <button id="drag-move" class="button" onclick="dragMoveBtn(event)">Drag</button>
    <button id="create-rectangle" class="button" onclick="createRectBtn(event)">Rectangle</button>
    <button id="create-tri" class="button" onclick="createTriBtn(event)">Triangle</button>
    <input type="color" name="" id="setcolor" value="#CCBF35" onchange="updateColor(event)" oninput="updateColor(event)">
</div>


<style>
    .toolbar {
        position: absolute;
    }

</style>
<script>
  import { onMount } from "svelte";

  let elements = [
    {
      type: "rect",
      coords: [200, 300],
      dimensions: [250, 200],
      color: "#ff8020",
    },
    {
      type: "rect",
      coords: [800, 500],
      dimensions: [200, 250],
      color: "#38ffc9",
    },
  ];

  let viewportOffset = [0, 0];

  let canvas;
  let ctx

  let globalColor = null

  onMount(() => {
    console.log(canvas);
    ctx = canvas.getContext("2d");

    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;

    //render at higher resolution and scale down
    let ocWidth = canvas.width;
    let ocHeight = canvas.height;
    let sharpness = 2;
    let zoom = 1;
    canvas.width = ocWidth * sharpness;
    canvas.height = ocHeight * sharpness;
    ctx.scale(sharpness * zoom, sharpness * zoom);

    console.log("Canvas: " + canvas.width + " , " + canvas.height);

    draw()
  });

  function draw() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    ctx.fillStyle = "#fafafa";
    ctx.strokeStyle = "#fafafa";
    ctx.fillRect(0, 0, canvas.width, canvas.height);

    for (let i = 0; i < elements.length; i++) {
      ctx.fillStyle = elements[i].color;

      //   console.log(elements[i]);

      let xPos = elements[i].coords[0] - viewportOffset[0];
      let yPos = elements[i].coords[1] - viewportOffset[1];

      let xSize = elements[i].dimensions[0];
      let ySize = elements[i].dimensions[1];

      switch (elements[i].type) {
        case "rect":
          ctx.fillRect(xPos, yPos, xSize, ySize);
          break;

        case "tri":
          ctx.beginPath();
          ctx.moveTo(xPos + xSize / 2, yPos);
          ctx.lineTo(xPos, yPos + ySize);
          ctx.lineTo(xPos + xSize, yPos + ySize);
          ctx.closePath(); // (superfluous, actually)
          ctx.fill();
          break;

        default:
          break;
      }
    }

    //   console.log(activeElements);

    if (activeElements.length > 0) {
      drawSelectionIndicator();
    }
  }

  function drawSelectionIndicator() {
    // console.log("draw");
    let selection = elements[activeElements[0]];

    ctx.beginPath(); // <---
    ctx.strokeStyle = "#4e8cff";
    ctx.rect(
      selection.coords[0] - 3 - viewportOffset[0],
      selection.coords[1] - 3 - viewportOffset[1],
      selection.dimensions[0] + 6,
      selection.dimensions[1] + 6
    );
    ctx.stroke();
  }

  let x = 0;
  let y = 0;

  let dragMode = false;
  let dragTool = false;

  let rectMode = false;
  let rectTool = false;

  let triMode = false;
  let triTool = false;

  let activeElem;

  let selection;

  function handleMousedown(e) {
    // console.log(e);
    // console.log(e.offsetX+ " , " + e.offsetY);

    // let oldOffset = viewportOffset

    // viewportOffset = [oldOffset[0] + e.offsetX - window.innerWidth / 2, oldOffset[1] +  e.offsetY  - window.innerHeight / 2]
    // console.log(viewportOffset);
    // draw()

    console.log(globalColor);

    if (dragTool) {
      dragMode = true;
      // console.log(dragMode);
      document.body.style.cursor = "grabbing";
    } else if (rectTool) {
      rectMode = true;
      // console.log(rectMode);

      let newRect = {
        type: "rect",
        coords: [e.offsetX + viewportOffset[0], e.offsetY + viewportOffset[1]],
        dimensions: [0, 0],
        color: globalColor,
      };

      elements.push(newRect);
      // console.log(elements);

      //activeElements can only be one element for now
      //save index of active element (last one when a rect is being created)
      activeElements[0] = elements.length - 1;

      // console.log(activeElements);

      activeElem = elements.length - 1;
      // console.log(activeElem);
    } else if (triTool) {
      triMode = true;

      let newTri = {
        type: "tri",
        coords: [e.offsetX + viewportOffset[0], e.offsetY + viewportOffset[1]],
        dimensions: [0, 0],
        color: globalColor,
      };

      elements.push(newTri);
      // console.log(elements);

      //activeElements can only be one element for now
      //save index of active element (last one when a rect is being created)
      activeElements[0] = elements.length - 1;
      console.log(activeElements);
      activeElem = elements.length - 1;
    } else {
      let xPos = e.offsetX + viewportOffset[0];
      let yPos = e.offsetY + viewportOffset[1];

      let cursorPos = [xPos, yPos];

      // console.log(cursorPos);
      activeElements = [];
      selection = selectFilter(cursorPos);
      console.log(selection);

      if (selection != null) {
        document.getElementById("setcolor").value = elements[selection].color;
        globalColor = elements[selection].color;
      }

      draw();
    }
  }

  let activeElements = [];

  //
  function selectFilter(_cursorPos) {
    //   console.log("Cursor:" + _cursorPos[0] + " , " + _cursorPos[1]);

    activeElements = [];

    for (let i = 0; i < elements.length; i++) {
      let elem = elements[i];

      //   console.log(i);
      //   console.log(elem);
      //   console.log("X Dimensions: " + elem.coords[0] + " , " + (elem.coords[0] + elem.dimensions[0]) + " Cursor: " + _cursorPos[0]);
      //   console.log("Y Dimensions: " + elem.coords[1] + " , " + (elem.coords[1] + elem.dimensions[1]) + " Cursor: " + _cursorPos[1]);

      //doesnt work with negative dimensions
      if (
        elem.coords[0] < _cursorPos[0] &&
        elem.coords[0] + elem.dimensions[0] > _cursorPos[0] &&
        elem.coords[1] < _cursorPos[1] &&
        elem.coords[1] + elem.dimensions[1] > _cursorPos[1]
      ) {
        //   console.log(elem);
        activeElem = i;

        activeElements.push(i);
      }
    }

    if (activeElements.length == 0) {
      console.log("no selection");
    } else {
      console.log("on top of elem " + activeElem);
    }
    return activeElements[0];
  }

  function handleMouseup(e) {
    if (dragTool) {
      dragMode = false;
      console.log(dragMode);
      document.body.style.cursor = "grab";
    } else if (!rectTool) {
      document.body.style.cursor = "auto";
    }

    if (rectTool) {
      rectMode = false;
    }

    if (triTool) {
      triMode = false;
    }
  }

  //update shape dimensions during drag
  function handleMousemove(e) {
    if (dragMode) {
      // console.log(e.movementX + " , " + e.movementY);

      viewportOffset = [
        viewportOffset[0] - e.movementX,
        viewportOffset[1] - e.movementY,
      ];

      // console.log(viewportOffset);
      draw();
    }

    if (rectMode) {
      let width = elements[activeElem].dimensions[0] + e.movementX;
      let height = elements[activeElem].dimensions[1] + e.movementY;

      elements[activeElem].dimensions = [width, height];

      draw();
    }

    if (triMode) {
      let width = elements[activeElem].dimensions[0] + e.movementX;
      let height = elements[activeElem].dimensions[1] + e.movementY;

      elements[activeElem].dimensions = [width, height];

      draw();
    }
  }

  function drawLine(context, x1, y1, x2, y2) {
    context.beginPath();
    context.strokeStyle = "black";
    context.lineWidth = 1;
    context.moveTo(x1, y1);
    context.lineTo(x2, y2);
    context.stroke();
    context.closePath();
  }

  function dragMoveBtn(e) {
    //toggle drag tool
    dragTool = !dragTool;

    console.log(e.target.classList);

    e.target.classList.toggle("active");

    if (dragTool) {
      document.body.style.cursor = "grab";
    } else {
      //exit drag tool
      document.body.style.cursor = "auto";
    }
  }

  function createRectBtn(e) {
    rectTool = !rectTool;

    e.target.classList.toggle("active");

    if (rectTool) {
      document.body.style.cursor = "crosshair";
    } else {
      //exit rect tool
      document.body.style.cursor = "auto";
    }
  }

  function createTriBtn(e) {
    triTool = !triTool;

    e.target.classList.toggle("active");

    if (triTool) {
      document.body.style.cursor = "crosshair";
    } else {
      //exit tri tool
      document.body.style.cursor = "auto";
    }
  }

//   let globalColor = document.getElementById("setcolor").value;

  function updateColor(e) {
    globalColor = e.target.value;

    if (activeElements.length > 0) {
      elements[activeElements[0]].color = globalColor;
    }

    draw();
  }
</script>

<canvas
  bind:this={canvas}
  on:mousemove={handleMousemove}
  on:mousedown={handleMousedown}
  on:mouseup={handleMouseup}
/>

<style>
  canvas {
    height: 100%;
    width: 100%;
    display: block;
  }
</style>

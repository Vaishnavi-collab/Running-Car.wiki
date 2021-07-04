body {
    margin: 0;
    background-image: linear-gradient(-225deg, #5271C4 0%, #B19FFF 48%, #ECA1FE 100%);
    overflow-y: hidden;
}

.night {
    height: 80vh;
    width: 70vw;
    margin: 5rem auto;
    background: url(./assets/night.jpg);
    background-size: cover;
    position: relative;
    box-shadow: 1px 2px 60px rgba(0,0,0,0.4);
    overflow-x: hidden;
}

.surface {
    height: 100px;
    width: 500%;
    background: url(./assets/newroad.jpg);
    display: block;
    position: absolute;
    bottom: 0%;
    left: 0%;
    background-repeat: repeat-x;
}

.car {
    position: absolute;
    bottom: 11%;
    left: 7%;
}

/*Animation*/
@keyframes moveRight {
    100%{transform: translateX(-2950px);
}
}

@keyframes suspension{
    100%{
        transform: translateY(-1px);
    }
    50%{
        transform: translateY(2px);
    }
    0%{
        transform: translateY(-1px);
    }
}

.moveRight{
    animation: moveRight 5s linear infinite;
}

.suspension{
    animation: suspension 1s linear infinite;
}
# Minicraft-gpt
Mincraft gpt
import * as THREE from 'https://cdn.jsdelivr.net/npm/three@0.158.0/build/three.module.js';
import { OrbitControls } from 'https://cdn.jsdelivr.net/npm/three@0.158.0/examples/jsm/controls/OrbitControls.js';

// Scene, caméra, rendu
const scene = new THREE.Scene();
scene.background = new THREE.Color(0x87CEEB);
const camera = new THREE.PerspectiveCamera(75, window.innerWidth/window.innerHeight, 0.1, 1000);
camera.position.set(5,5,15);

const renderer = new THREE.WebGLRenderer({canvas: document.getElementById('gameCanvas')});
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.shadowMap.enabled = true;

// Contrôles caméra
const controls = new OrbitControls(camera, renderer.domElement);
controls.enableDamping = true;
controls.enablePan = false;
controls.minDistance = 1;
controls.maxDistance = 100;

// Lumière
const light = new THREE.DirectionalLight(0xffffff, 1);
light.position.set(10,20,10);
light.castShadow = true;
scene.add(light);

const ambientLight = new THREE.AmbientLight(0xcccccc, 0.3);
scene.add(ambientLight);

// Textures blocs
const loader = new THREE.TextureLoader();
const textures = {
    grass: loader.load('textures/grass.png'),
    dirt: loader.load('textures/dirt.png'),
    stone: loader.load('textures/stone.png')
};

// Création du monde
const worldSize = {x:20, y:5, z:20};
const world = [];

for(let x=0;x<worldSize.x;x++){
    world[x]=[];
    for(let y=0;y<worldSize.y;y++){
        world[x][y]=[];
        for(let z=0;z<worldSize.z;z++){
            let type = (y==0)? 'grass' : (y==1)? 'dirt' : null;
            if(type){
                let cubeGeo = new THREE.BoxGeometry(1,1,1);
                let cubeMat = new THREE.MeshPhongMaterial({map:textures[type]});
                let cube = new THREE.Mesh(cubeGeo, cubeMat);
                cube.position.set(x,y,z);
                cube.castShadow=true;
                cube.receiveShadow=true;
                scene.add(cube);
                world[x][y][z]=cube;
            } else world[x][y][z]=null;
        }
    }
}

// Inventaire simplifié
let selectedBlock = 'grass';
window.addEventListener('keydown', (e)=>{
    if(e.key==='1') selectedBlock='grass';
    if(e.key==='2') selectedBlock='dirt';
    if(e.key==='3') selectedBlock='stone';
});

// Poser et casser blocs
const raycaster = new THREE.Raycaster();
const mouse = new THREE.Vector2();

window.addEventListener('mousedown', (e)=>{
    mouse.x = ( e.clientX / window.innerWidth ) * 2 - 1;
    mouse.y = - ( e.clientY / window.innerHeight ) * 2 + 1;

    raycaster.setFromCamera(mouse, camera);
    const intersects = raycaster.intersectObjects(scene.children);
    if(intersects.length>0){
        const intersect = intersects[0];
        if(e.button===0){ // clic gauche = casser
            scene.remove(intersect.object);
        }
        if(e.button===2){ // clic droit = poser
            const pos = intersect.point.clone().add(intersect.face.normal);
            const x = Math.round(pos.x), y = Math.round(pos.y), z = Math.round(pos.z);
            if(x>=0 && x<worldSize.x && y>=0 && y<worldSize.y && z>=0 && z<worldSize.z){
                const cubeGeo = new THREE.BoxGeometry(1,1,1);
                const cubeMat = new THREE.MeshPhongMaterial({map:textures[selectedBlock]});
                const cube = new THREE.Mesh(cubeGeo, cubeMat);
                cube.position.set(x,y,z);
                cube.castShadow=true;
                cube.receiveShadow=true;
                scene.add(cube);
                world[x][y][z]=cube;
            }
        }
    }
});

// Bloquer menu contextuel clic droit
window.addEventListener('contextmenu', (e)=>e.preventDefault());

// Boucle animation
function animate(){
    requestAnimationFrame(animate);
    controls.update();
    renderer.render(scene, camera);
}

animate();

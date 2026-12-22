const bloodParticles = [];

function spawnBlood(position) {
    for (let i = 0; i < 6; i++) {
        const blood = new THREE.Mesh(
            new THREE.BoxGeometry(0.045, 0.045, 0.045),
            new THREE.MeshBasicMaterial({
                color: 0x781818
            })
        );

        blood.position.copy(position);

        scene.add(blood);

        bloodParticles.push({
            mesh: blood,
            velocity: new THREE.Vector3(
                (Math.random() - 0.5) * 2,
                Math.random() * 1.5,
                (Math.random() - 0.5) * 2
            ),
            life: 0.5
        });
    }
}

function updateBlood(dt) {
    for (let i = bloodParticles.length - 1; i >= 0; i--) {
        const p = bloodParticles[i];

        p.life -= dt;
        p.velocity.y -= 9.8 * dt;
        p.mesh.position.addScaledVector(p.velocity, dt);

        if (p.life <= 0) {
            scene.remove(p.mesh);
            p.mesh.geometry.dispose();
            p.mesh.material.dispose();
            bloodParticles.splice(i, 1);
        }
    }
}

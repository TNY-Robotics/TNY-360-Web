<template>
    <div>
        <div v-for="(leg, index) in joints" :key="leg.name" class="show-up p-2 lg:p-4" :class="`delay-${index * 100}`">
            <div class="flex items-center justify-start space-x-4">
                <h2 class="font-bold text-xl"> {{ leg.name }} </h2>
            </div>
            <div class="flex flex-col lg:flex-row justify-evenly">
                <div v-for="joint in leg.joints" :key="joint.id" class="p-4">
                    <DashJointControlBox :jointId="joint.id" :name="joint.name" :range="joint.range" :shouldUpdate="shouldUpdate" v-model:blockUpdates="joint.blockUpdates" />
                </div>
            </div>
        </div>
    </div>
</template>

<script lang="ts" setup>
const shouldUpdate = ref(true);
const joints = reactive([
    {
        index: 0,
        name: 'Front Left Leg',
        joints: [
            { id: 0, name: 'Hip Roll', range: [-45, 45], blockUpdates: false },
            { id: 1, name: 'Hip Pitch', range: [-135, 45], blockUpdates: false },
            { id: 2, name: 'Knee Pitch', range: [0, 150], blockUpdates: false },
        ],
    },
    {
        index: 1,
        name: 'Back Left Leg',
        joints: [
            { id: 3, name: 'Hip Roll', range: [-45, 45], blockUpdates: false },
            { id: 4, name: 'Hip Pitch', range: [-135, 45], blockUpdates: false },
            { id: 5, name: 'Knee Pitch', range: [0, 150], blockUpdates: false },
        ],
    },
    {
        index: 2,
        name: 'Back Right Leg',
        joints: [
            { id: 6, name: 'Hip Roll', range: [-45, 45], blockUpdates: false },
            { id: 7, name: 'Hip Pitch', range: [-135, 45], blockUpdates: false },
            { id: 8, name: 'Knee Pitch', range: [0, 150], blockUpdates: false },
        ],
    },
    {
        index: 3,
        name: 'Front Right Leg',
        joints: [
            { id: 9, name: 'Hip Roll', range: [-45, 45], blockUpdates: false },
            { id: 10, name: 'Hip Pitch', range: [-135, 45], blockUpdates: false },
            { id: 11, name: 'Knee Pitch', range: [0, 150], blockUpdates: false },
        ],
    },
    // TODO : Ears
]);

watch(joints, () => {
    // for all joints, if one asks to block, we block everything
    shouldUpdate.value = !joints.some(leg => leg.joints.some(joint => joint.blockUpdates));
}, { deep: true });

</script>

<style></style>
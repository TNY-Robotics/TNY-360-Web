<template>
    <div class="flex flex-col space-y-6 border-2 border-slate-200 dark:border-slate-700 p-4 rounded-lg">
        <div class="flex justify-between items-center">
            <div class="flex space-x-4">
                <p class="text-lg font-semibold whitespace-nowrap "> {{ name }} </p>
                <UButton class="w-fit h-fit" :color="enabledLoading? 'neutral' : (enabled? 'success': 'error')" variant="soft" @click="toggleEnabled" :icon="enabled? 'i-lucide-check' : 'i-lucide-x'" trailing :loading="enabledLoading">
                    {{ enabled? 'Enabled' : 'Disabled' }}
                </UButton>
            </div>
            <!-- <UButton icon="lucide:pocket-knife" color="neutral" variant="soft" @click="onAdvancedClicked" /> -->
        </div>
        <div class="flex flex-col space-y-3">
            <div class="flex space-x-8 justify-between items-center">
                <p> Position </p>
                <p> {{ askedAngle }}° </p>
            </div>
            <USlider class="w-full" :min="range[0]" :max="range[1]" :step="1" v-model="askedAngle" />
            <div class="flex space-x-4 items-center justify-evenly">
                <div class="flex flex-col space-y-1">
                    <p> Target Angle </p>
                    <span class="bg-slate-200 dark:bg-slate-700 px-1 py-0.5 rounded text-center"> {{ targetAngle }}° </span>
                </div>
                <div class="flex flex-col space-y-1">
                    <p> Current Angle </p>
                    <span class="bg-slate-200 dark:bg-slate-700 px-1 py-0.5 rounded text-center"> {{ currentAngle }}° </span>
                </div>
            </div>
        </div>
        <div class="flex flex-col space-y-3">
            <div class="flex space-x-8 justify-between items-center">
                <p> Calibration </p>
                <UButton class="w-fit h-fit" variant="soft" disabled :color="getCalibColor(calibrationStateFlag)" :label="getCalibLabel(calibrationStateFlag)"/>
            </div>
            <div class="flex justify-between items-center space-x-4">
                <UButton class="w-fit h-fit" variant="soft" label="Calibrate" icon="i-lucide-ruler" @click="onCalibrateClicked" />
                <UButton class="w-fit h-fit" v-if="calibrationStateFlag === JointCalibration_CalibrationStateFlag.CALIBRATED" variant="soft" color="error" :loading="deleteCalibBtnLoading"
                    label="Delete Calibration" icon="i-lucide-trash" trailing @click="onDeleteCalibrationClicked" />
            </div>
        </div>
    </div>
    <DashJointCalibrationModal :jointId="jointId" :name="name" v-model:open="calibrationModalOpen" />
    <!-- <DashJointMotorAdvancedModal :driverIndex="driverIndex" :readerIndex="readerIndex" :name="name" v-model:open="advancedModalOpen" /> -->
</template>

<script lang="ts" setup>
import { JointCalibration_CalibrationStateFlag } from '@tny-robotics/sdk';
import { DEG2RAD, RAD2DEG } from 'three/src/math/MathUtils';

const tny = useTNY360();

const props = defineProps<{
    jointId: number;
    name: string;
    range: number[];
    shouldUpdate: boolean;
}>();

const blockUpdatesModel = defineModel<boolean>('blockUpdates', { required: true });

const advancedModalOpen = ref(false);
function onAdvancedClicked() {
    advancedModalOpen.value = true;
}
watch(advancedModalOpen, (newVal) => {
    blockUpdatesModel.value = newVal;
});

const enabled = ref(false);
const enabledLoading = ref(false);
async function toggleEnabled() {
    await sendEnabled(props.jointId, !enabled.value);
    enabled.value = !enabled.value;
}
async function sendEnabled(jointId: number, enabled: boolean) {
    enabledLoading.value = true;
    await tny.value?.joint.setEnabled(jointId, enabled);
    enabledLoading.value = false;
}

const askedAngle = ref(Math.round(((props.range[0]||0) + (props.range[1]||0)) / 2));
const targetAngle = ref(0);
const currentAngle = ref(0);

const onAskedAngleChangedTimeout = ref<number | null>(null);
watch(askedAngle, (newAngle) => {
    if (onAskedAngleChangedTimeout.value !== null) {
        clearTimeout(onAskedAngleChangedTimeout.value);
    }
    onAskedAngleChangedTimeout.value = setTimeout(async () => {
        await tny.value?.joint.setTargetAngle(props.jointId, DEG2RAD * newAngle);
    }, 100);
});

const calibrationStateFlag = ref<JointCalibration_CalibrationStateFlag>(JointCalibration_CalibrationStateFlag.UNCALIBRATED);
function getCalibColor(state: JointCalibration_CalibrationStateFlag) {
    return ({
        [JointCalibration_CalibrationStateFlag.UNCALIBRATED]: 'error',
        [JointCalibration_CalibrationStateFlag.CALIBRATING]: 'warning',
        [JointCalibration_CalibrationStateFlag.CALIBRATED]: 'success',
        [JointCalibration_CalibrationStateFlag.ERROR]: 'error',
    }[state]) as 'error'|'warning'|'success';
}
function getCalibLabel(state: JointCalibration_CalibrationStateFlag) {
    return ({
        [JointCalibration_CalibrationStateFlag.UNCALIBRATED]: 'Uncalibrated',
        [JointCalibration_CalibrationStateFlag.CALIBRATING]: 'Calibrating',
        [JointCalibration_CalibrationStateFlag.CALIBRATED]: 'Calibrated',
        [JointCalibration_CalibrationStateFlag.ERROR]: 'Error',
    }[state]) as string;
}

const calibrationModalOpen = ref(false);
function onCalibrateClicked() {
    calibrationModalOpen.value = true;
}

const deleteCalibBtnLoading = ref(false);
async function onDeleteCalibrationClicked() {
    deleteCalibBtnLoading.value = true;
    try {
        await tny.value?.joint.deleteCalibrationData(props.jointId);
    } catch (err) {
        console.error("Error deleting calibration data :", err);
    }
    deleteCalibBtnLoading.value = false;
    calibrationStateFlag.value = (await tny.value?.joint.getCalibrationState(props.jointId))?.flag || JointCalibration_CalibrationStateFlag.UNCALIBRATED;
}

watch(calibrationModalOpen, async (newVal) => {
    calibrationStateFlag.value = (await tny.value?.joint.getCalibrationState(props.jointId))?.flag || JointCalibration_CalibrationStateFlag.UNCALIBRATED;
    enabled.value = await tny.value?.joint.getEnabled(props.jointId) || false;
});

let shouldFetchInfos = false;
async function fetchInfosContinuous() {
    if (!props.shouldUpdate) {
        // skip updates
        if (shouldFetchInfos) setTimeout(fetchInfosContinuous, 500);
        return;
    }

    try {
        enabled.value = await tny.value?.joint.getEnabled(props.jointId) || false;
        calibrationStateFlag.value = (await tny.value?.joint.getCalibrationState(props.jointId))?.flag || JointCalibration_CalibrationStateFlag.UNCALIBRATED;
        targetAngle.value = Math.round((await tny.value?.joint.getTargetAngle(props.jointId) ?? 0) * RAD2DEG);
        currentAngle.value = Math.round((await tny.value?.joint.getCurrentAngle(props.jointId) ?? 0) * RAD2DEG);
    } catch (err) {
        if ((err as Error).message.toLowerCase().includes('timed out')) {
            // robot is overloaded, wait a bit
            await new Promise(resolve => setTimeout(resolve, 1000));
        } else {
            console.error("Error fetching joint infos:", err);
        }
    }

    if (shouldFetchInfos) setTimeout(fetchInfosContinuous, 500);
}

onMounted(async () => {
    shouldFetchInfos = true;
    fetchInfosContinuous();
});

onUnmounted(() => {
    shouldFetchInfos = false;
})
</script>

<style></style>
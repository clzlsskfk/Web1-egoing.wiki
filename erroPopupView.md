<script setup>
import { storeToRefs } from 'pinia'
import { ref, reactive, onMounted, watch, markRaw } from 'vue';
import { useLanguageStore } from '@/stores/language'
import { useCommonStore } from '@/stores/common';

const languageStore = useLanguageStore();
const commonStore = useCommonStore();

const { commonApiError } = storeToRefs(languageStore)
const props = defineProps({
  isOpen: Boolean,
});
// state
const state = reactive({
    errorMessage: '',
})
watch(commonApiError, () => {
    state.errorMessage = commonApiError.value;
})
onMounted(() => {
    state.errorMessage = commonApiError.value;
});
function onApplyClick()
{
    location.reload(true);
    emit('modal-close');
}
const emit = defineEmits(["modal-close"]);
</script>
<template>
    <div id="errorModal" :class="props.isOpen ? 'modal open' : 'modal' ">
        <div class="modal-body">
        <p>
            {{ state.errorMessage }}
        </p>
        </div>
        <div class="modal-footer">
            <div class="btn-wrap">
                <a class="btn btn-red jc-center" @click="onApplyClick()">OK</a>
            </div>
        </div>
    </div>
    <!--백드롭-->
    <div class="backdrop"></div>
</template>
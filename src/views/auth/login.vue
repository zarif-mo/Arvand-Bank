<script setup lang="ts">
import BaseButton from '@/components/base/BaseButton.vue';
import BaseInput from '@/components/base/BaseInput.vue';
import BaseLogo from '@/components/base/BaseLogo.vue';
import InputPassword from '@/components/InputPassword.vue';
import { ref } from 'vue';

const username = ref('')
const password = ref('')
</script>

<template>
    <div class="s-full login-image flex items-center justify-center">
        <div class="mx-4 md:mx-0 rounded-4 p-10 bg-white flex flex-col items-center w-full max-w-490px text-primary-700 text-body-5">
            <BaseLogo typography class="h-51px" />
            <p class="mt-4 text-center">مشتری گرامی در صورت بروز مشکل در هنگام ورود به نت بانک، خواهشمند است حافظه نهان مرورگر خود را پاک نمایید.</p>
            <div class="mt-10 w-full">
                <BaseInput v-model="username" name="username" type="text" placeholder="نام کاربری" class="w-full" />
                <InputPassword name="password" class="w-full mt-6" v-model="password" />
                <BaseButton class="w-full mt-10">ورود</BaseButton>
                <BaseButton class="w-full mt-4" style-type="text" color="neutral">نیاز به راهنمایی دارید؟</BaseButton>
            </div>
        </div>
    </div>
</template>

<style scoped>
.login-image {
    background-image: url(@/assets/images/login-background.png);
    background-position: center;
    background-repeat: no-repeat;
}
</style>
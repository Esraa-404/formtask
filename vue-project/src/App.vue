<!-- <template>
  <div>
    <h1>My Form App</h1>
    <MyForm />
  </div>
</template>

<script>
import MyForm from './components/MyForm.vue'

export default {
  name: 'App',
  components: {
    MyForm
  }
}
</script>

<style>
/* ممكن تسيبي الستايل فاضي دلوقتي */
</style> -->


<!-- <template>
  <div>
    <!-- هنا بستعمل الـ component واسمه MyForm -->
    <!-- وبابعت له قيمة جوّه الـ prop اللي اسمه message -->
    <!-- <MyForm message="Hello from App.vue" />
  </div>
</template> -->

<!-- <script>
import MyForm from './components/MyForm.vue'  // باستورد الكومبوننت

export default {
  name: 'App',
  components: {
    MyForm // بعرّف Vue إن الكومبوننت ده متاح للاستخدام جوّه الـ template
  }
}
</script>  -->

<template>
<ButtonCounter name="Esraa" phnum=012718065664 email="esraaaboelnasr@gmail.com"/>
<!-- <counterComponent></counterComponent> -->
<counterComponent>
  <h3> trying tle slot</h3>
</counterComponent>

</template>
<script setup>
import ButtonCounter from './components/ButtonCounter.vue';
import counterComponent from './components/counter.vue';

</script>

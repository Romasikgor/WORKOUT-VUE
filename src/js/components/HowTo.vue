<template>
    <div>
        <h2>Не знаете с чего начать?</h2>
        <p>Программы предлагают ежедневные рекомендации в интерактивном календаре</p>
        <div class="blocks" :style="'left: ' + left + 'px'">
            <div class="item">
                <h3>Видео тренировки</h3>
                <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit</p>
                <i class="fas fa-arrow-right"></i>
            </div>
            <div class="item">
                <h3>Программа курса</h3>
                <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit</p>
                <i class="fas fa-arrow-right"></i>
            </div>
            <div class="item">
                <h3>Тарифы</h3>
                <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit</p>
                <i class="fas fa-arrow-right"></i>
            </div>
            <div class="item">
                <h3>Полный доступ</h3>
                <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit</p>
                <i class="fas fa-arrow-right"></i>
            </div>
            <div class="item">
                <h3>Інструкція</h3>
                <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit</p>
                <i class="fas fa-arrow-right"></i>
            </div>
            <div class="item">
                <h3>Документація</h3>
                <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit</p>
                <i class="fas fa-arrow-right"></i>
            </div>
            <div class="item">
                <h3>Спортивне харчування</h3>
                <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit</p>
                <i class="fas fa-arrow-right"></i>
            </div>
            <div class="item">
                <h3>Список тренерів</h3>
                <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit</p>
                <i class="fas fa-arrow-right"></i>
            </div>
        </div>
        <div class="arrows">
            <i class="fa-solid fa-circle-arrow-left fa-4x" v-if="this.left !=0" @click="moveBlock('prev')"></i>
            <i class="fa-solid fa-circle-arrow-right next fa-4x" v-if="this.left >= -2100" @click="moveBlock('next')"></i>
        </div>
    </div>
</template>

<script>
export default {
    data() {
        return {
            left: 0
        }
    },
    methods: {
        moveBlock(value) {
            let add=300;
            if(value=='next' && this.left >= -2100)
                this.left -=add;
            else if (value=='prev' && this.left !=0)
                this.left+=add;
        }
    }
}
</script>

<style lang="scss" scoped>
h2 {
    margin-top: 80px;
    font-size: 2.4em;
}

p {
    color: #9B9A97;
    margin-top: 15px;
}

.blocks {
    display: flex;
    margin-top: 35px;
    margin-bottom: 50px;
    width: 2600px;
    position: relative;
    transition: left 500ms ease;

    .item {
        background: #323443;
        padding: 30px 25px;
        border-radius: 12px;
        width: 250px;

        &:not(:last-of-type) {
            margin-right: 25px;
        }

        p {
            color: #9B9A97;
        }

        i {
            float: right;
            font-size: 1.2em;
            position: relative;
            bottom: 25px;
            margin-left: 10px;
        }
    }
}

.arrows {
    margin-bottom: 150px;
    margin-right: 30px;

    i {
        cursor: pointer;
        transition: transform 500ms ease;

        &:hover {
            transform: scale(1.1);
        }
    }
}
</style>
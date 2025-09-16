<template>
	<view class="discover-container">
		<!-- 搜索栏 -->
		<view class="search-bar">
			<view class="search-input">
				<text class="search-icon">🔍</text>
				<input placeholder="搜索美食、商家" placeholder-class="placeholder" />
			</view>
		</view>
		
		<!-- 轮播图 -->
		<view class="banner-section">
			<swiper class="banner-swiper" indicator-dots autoplay circular>
				<swiper-item v-for="(item, index) in banners" :key="index">
					<image :src="item.image" class="banner-image" mode="aspectFill"></image>
				</swiper-item>
			</swiper>
		</view>
		
		<!-- 分类导航 -->
		<view class="category-section">
			<view class="category-grid">
				<view  class="category-item" v-for="(category, index) in categories" :key="index" @click="navigateToCategory(category)">
					<view class="category-icon" >
						<image :src="category.icon" class="icon-img"></image>
					</view>
					<text class="category-name">{{category.name}}</text>
				</view>
			</view>
		</view>
		
		<!-- 推荐商家 -->
		<view class="recommend-section">
			<view class="section-header">
				<text class="section-title">推荐商家</text>
				<text class="more-text">更多 ></text>
			</view>
			<view class="restaurant-list">
				<view class="restaurant-item" v-for="(restaurant, index) in restaurants" :key="index" @click="navigateToCategory(category)">
					<image :src="restaurant.image" class="restaurant-image" mode="aspectFit"></image>
					<view class="restaurant-info">
						<text class="restaurant-name">{{restaurant.name}}</text>
						<text class="restaurant-rating">⭐ {{restaurant.rating}}</text>
						<text class="restaurant-desc">{{restaurant.description}}</text>
						<text class="restaurant-delivery">配送费 ¥{{restaurant.deliveryFee}} | {{restaurant.deliveryTime}}分钟</text>
					</view>
				</view>
			</view>
		</view>
	</view>
</template>

<script>
export default {
	data() {
		return {
			banners: [
				{ image: '/static/orange-waimai-index/banner1.jpeg' }
				
			],
			categories: [
				{ name: '快餐便当', icon: '/static/orange-waimai-index/08.png', color: '#FF6B6B' },
				{ name: '特色菜系', icon: '/static/orange-waimai-index/02.png', color: '#4ECDC4' },
				{ name: '甜点饮品', icon: '/static/orange-waimai-index/03.png', color: '#45B7D1' },
				{ name: '水果生鲜', icon: '/static/orange-waimai-index/04.png', color: '#96CEB4' },
				{ name: '鲜花蛋糕', icon: '/static/orange-waimai-index/05.png', color: '#DDA0DD' },
				{ name: '川味火锅', icon: '/static/orange-waimai-index/07.png', color: '#98D8C8' },
				{ name: '医药健康', icon: '/static/orange-waimai-index/06.png', color: '#98D8C8' },
				{ name: '更多分类', icon: '/static/orange-waimai-index/01.png', color: '#F7DC6F' }
			],
			restaurants: [
				{
					name: '苏州菜',
					rating: 4.8,
					description: '特色糖水，流连忘返',
					deliveryFee: 3,
					deliveryTime: 30,
					image: '/static/orange-waimai-index/001.jpeg'
				},
				{
					name: '粥饼事故',
					rating: 4.6,
					description: '好粥是现熬出来的',
					deliveryFee: 5,
					deliveryTime: 35,
					image: '/static/orange-waimai-index/002.jpeg'
				},
				{
					name: '西江水煮',
					rating: 4.9,
					description: '绝味水煮,百年味道',
					deliveryFee: 8,
					deliveryTime: 40,
					image: '/static/orange-waimai-index/003.jpeg'
				}
			]
		}
	},
	methods: {
	
		navigateToCategory(category) {
			console.log('category')
			uni.navigateTo({
				url: '/pages/goods/manage'
			})
				
		}
	}
}
</script>

<style scoped>
.discover-container {
	background-color: #f8f8f8;
	min-height: 100vh;
}

.search-bar {
	padding: 20rpx;
	background-color: #ffffff;
}

.search-input {
	display: flex;
	align-items: center;
	background-color: #f5f5f5;
	border-radius: 25rpx;
	padding: 15rpx 25rpx;
}

.search-icon {
	margin-right: 15rpx;
	font-size: 32rpx;
}

.search-input input {
	flex: 1;
	font-size: 28rpx;
}

.placeholder {
	color: #999;
}

.banner-section {
	margin: 20rpx;
}

.banner-swiper {
	height: 300rpx;
	border-radius: 15rpx;
	overflow: hidden;
}

.banner-image {
	width: 100%;
	height: 100%;
}

.category-section {
	background-color: #ffffff;
	margin: 20rpx;
	border-radius: 15rpx;
	padding: 30rpx 20rpx;
}

.category-grid {
	display: flex;
	flex-wrap: wrap;
	justify-content: space-between;
}

.category-item {
	width: 22%;
	display: flex;
	flex-direction: column;
	align-items: center;
	margin-bottom: 30rpx;
}

.category-icon {
	width: 80rpx;
	height: 80rpx;
	border-radius: 50%;
	display: flex;
	align-items: center;
	justify-content: center;
	margin-bottom: 15rpx;
}

.icon-text {
	font-size: 36rpx;
}

.category-name {
	font-size: 24rpx;
	color: #333;
	text-align: center;
}

.recommend-section {
	background-color: #ffffff;
	margin: 20rpx;
	border-radius: 15rpx;
	padding: 30rpx 20rpx;
}

.section-header {
	display: flex;
	justify-content: space-between;
	align-items: center;
	margin-bottom: 30rpx;
}

.section-title {
	font-size: 32rpx;
	font-weight: bold;
	color: #333;
}

.more-text {
	font-size: 26rpx;
	color: #999;
}

.restaurant-list {
	display: flex;
	flex-direction: column;
	gap: 30rpx;
}

.restaurant-item {
	display: flex;
	gap: 20rpx;
	padding-bottom: 30rpx;
	border-bottom: 1rpx solid #f0f0f0;
}

.restaurant-item:last-child {
	border-bottom: none;
	padding-bottom: 0;
}

.restaurant-image {
	width: 160rpx;
	height: 160rpx;
	border-radius: 10rpx;
}

.restaurant-info {
	flex: 1;
	display: flex;
	flex-direction: column;
	justify-content: space-between;
}

.restaurant-name {
	font-size: 30rpx;
	font-weight: bold;
	color: #333;
	margin-bottom: 10rpx;
}

.restaurant-rating {
	font-size: 26rpx;
	color: #ff6b35;
	margin-bottom: 10rpx;
}

.restaurant-desc {
	font-size: 26rpx;
	color: #666;
	margin-bottom: 10rpx;
}

.restaurant-delivery {
	font-size: 24rpx;
	color: #999;
}
.icon-img {
	width: 60rpx;
	height: 60rpx;
	vertical-align: middle;
}
</style> 
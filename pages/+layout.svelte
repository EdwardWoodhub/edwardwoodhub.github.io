<script>
	import '@evidence-dev/tailwind/fonts.css';
	import '../app.css';
	import { EvidenceDefaultLayout } from '@evidence-dev/core-components';
	import { onMount, afterUpdate } from 'svelte';
	export let data;

	// 自动为全站普通 Markdown 表格包裹横向/纵向可滚动容器，无需改动任何 .md 文件
	function wrapMarkdownTables() {
		if (typeof document === 'undefined') return;
		const tables = document.querySelectorAll('.markdown table:not([class*="data-table"]), main table:not([class*="data-table"])');
		tables.forEach((table) => {
			if (!table.parentElement?.classList.contains('matrix-scroll-wrapper')) {
				const wrapper = document.createElement('div');
				wrapper.className = 'matrix-scroll-wrapper';
				table.parentNode.insertBefore(wrapper, table);
				wrapper.appendChild(table);
			}
		});
	}

	onMount(wrapMarkdownTables);
	afterUpdate(wrapMarkdownTables);
</script>

<EvidenceDefaultLayout {data}>
	<slot slot="content" />
</EvidenceDefaultLayout>

<style>
	/* 1. 外层可滚动容器：支持手机端手指左右滑动 + 长表格上下滑动 */
	:global(.matrix-scroll-wrapper) {
		width: 100%;
		max-width: 100%;
		max-height: 75vh; /* 超过屏幕高度 75% 时开启内部上下滚动以触发第一行吸顶 */
		overflow: auto;
		-webkit-overflow-scrolling: touch; /* iOS 丝滑惯性滚动 */
		border: 2px solid #9ca3af; /* 替代外框，防止 sticky 滚动时外框断开 */
		margin: 1rem 0;
		background-color: #ffffff;
	}

	/* 2. 表格本体：使用 separate + border-spacing: 0 确保 sticky 冻结列/行边框不消失 */
	:global(.matrix-scroll-wrapper table) {
		border-collapse: separate;
		border-spacing: 0;
		width: max-content; /* 手机端允许撑开实际宽度触发横向滑动 */
		min-width: 100%;    /* 桌面端依然铺满全宽 */
		margin: 0;
	}

	/* 3. 通用单元格网格线（用右边框+下边框拼接，避免双线加粗） */
	:global(.matrix-scroll-wrapper th),
	:global(.matrix-scroll-wrapper td) {
		border-right: 1px solid #d1d5db;
		border-bottom: 1px solid #d1d5db;
		padding: 8px 12px;
		background-color: #ffffff; /* 必须设置不透明背景色，否则滑动时底层文字会透出来 */
	}

	/* 去掉最右列和最底行的多余内边框，与外容器边框贴合 */
	:global(.matrix-scroll-wrapper tr > *:last-child) {
		border-right: none;
	}
	:global(.matrix-scroll-wrapper tbody tr:last-child > td) {
		border-bottom: none;
	}

	/* 4. 固定第一行（上下滑动冻结）+ 粗底线 */
	:global(.matrix-scroll-wrapper thead th) {
		position: sticky;
		top: 0;
		z-index: 20;
		background-color: #f9fafb;
		border-bottom: 2px solid #9ca3af;
		text-align: center;
		font-weight: bold;
	}

	/* 5. 固定第一列（左右滑动冻结）+ 粗右线 */
	:global(.matrix-scroll-wrapper th:first-child),
	:global(.matrix-scroll-wrapper td:first-child) {
		position: sticky;
		left: 0;
		z-index: 10;
		background-color: #f9fafb;
		border-right: 2px solid #9ca3af;
		text-align: center;
		font-weight: bold;
	}

	/* 6. 左上角交叉单元格（同时固定在顶部和左侧，层级最高） */
	:global(.matrix-scroll-wrapper thead th:first-child) {
		z-index: 30;
		background-color: #f3f4f6;
	}

	/* 7. 其余内容单元格左对齐，并防止过窄挤压 */
	:global(.matrix-scroll-wrapper td:not(:first-child)) {
		text-align: left;
		min-width: 160px;
	}
</style>

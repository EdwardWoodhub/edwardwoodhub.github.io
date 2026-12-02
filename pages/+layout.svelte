<script>
	import '@evidence-dev/tailwind/fonts.css';
	import '../app.css';
	import { EvidenceDefaultLayout } from '@evidence-dev/core-components';
	import { onMount, afterUpdate } from 'svelte';
	export let data;

	// 自动为全站普通 Markdown 表格包裹横向/纵向可滚动容器，排除 Evidence 内置 DataTable
	function wrapMarkdownTables() {
		if (typeof document === 'undefined') return;
		const tables = document.querySelectorAll(
			'.markdown table:not([class*="data-table"]), main table:not([class*="data-table"])'
		);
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
	/* 0. 定义白天与黑夜模式的颜色变量 */
	:global(.matrix-scroll-wrapper) {
		--matrix-bg: #ffffff;
		--matrix-header-bg: #f9fafb;
		--matrix-corner-bg: #f3f4f6;
		--matrix-border-outer: #9ca3af;
		--matrix-border-inner: #d1d5db;
		--matrix-text: inherit;
	}

	/* 适配 Evidence / Tailwind 黑夜模式（兼容 .dark 与 data-theme="dark"） */
	:global(html.dark .matrix-scroll-wrapper),
	:global(.dark .matrix-scroll-wrapper),
	:global([data-theme="dark"] .matrix-scroll-wrapper) {
		--matrix-bg: #111827;          /* 深灰黑底色 */
		--matrix-header-bg: #1f2937;   /* 表头/首列略亮底色 */
		--matrix-corner-bg: #374151;   /* 左上角交叉格底色 */
		--matrix-border-outer: #6b7280;/* 粗交叉线与外框 */
		--matrix-border-inner: #374151;/* 细网格线 */
		--matrix-text: #f3f4f6;        /* 浅灰白文字 */
	}

	/* 1. 外层可滚动容器：支持手机端左右滑动 + 长表格上下滑动 */
	:global(.matrix-scroll-wrapper) {
		width: 100%;
		max-width: 100%;
		max-height: 75vh;
		overflow: auto;
		-webkit-overflow-scrolling: touch;
		border: 2px solid var(--matrix-border-outer);
		margin: 1rem 0;
		background-color: var(--matrix-bg);
		color: var(--matrix-text);
	}

	/* 2. 表格本体：separate + border-spacing: 0 保障 sticky 冻结行列边框不丢失 */
	:global(.matrix-scroll-wrapper table) {
		border-collapse: separate;
		border-spacing: 0;
		width: max-content;
		min-width: 100%;
		margin: 0;
	}

	/* 3. 通用单元格网格线（不透明背景防止滑动时底层文字透出） */
	:global(.matrix-scroll-wrapper th),
	:global(.matrix-scroll-wrapper td) {
		border-right: 1px solid var(--matrix-border-inner);
		border-bottom: 1px solid var(--matrix-border-inner);
		padding: 8px 12px;
		background-color: var(--matrix-bg);
	}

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
		background-color: var(--matrix-header-bg);
		border-bottom: 2px solid var(--matrix-border-outer);
		text-align: center;
		font-weight: bold;
	}

	/* 5. 固定第一列（左右滑动冻结）+ 粗右线 */
	:global(.matrix-scroll-wrapper th:first-child),
	:global(.matrix-scroll-wrapper td:first-child) {
		position: sticky;
		left: 0;
		z-index: 10;
		background-color: var(--matrix-header-bg);
		border-right: 2px solid var(--matrix-border-outer);
		text-align: center;
		font-weight: bold;
	}

	/* 6. 左上角交叉单元格（同时固定在顶部和左侧，最高层级） */
	:global(.matrix-scroll-wrapper thead th:first-child) {
		z-index: 30;
		background-color: var(--matrix-corner-bg);
	}

	/* 7. 其余内容单元格左对齐 */
	:global(.matrix-scroll-wrapper td:not(:first-child)) {
		text-align: left;
		min-width: 160px;
	}
</style>

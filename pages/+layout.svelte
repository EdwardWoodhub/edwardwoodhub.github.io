<script>
	import '@evidence-dev/tailwind/fonts.css';
	import '../app.css';
	import { EvidenceDefaultLayout } from '@evidence-dev/core-components';
	export let data;
</script>

<EvidenceDefaultLayout {data}>
	<slot slot="content" />
</EvidenceDefaultLayout>

<style>
	/* 经典矩阵交叉线效果：自动作用于全站所有普通 Markdown 表格，排除 Evidence 内置 DataTable 组件 */
	:global(.markdown table:not([class*="data-table"])),
	:global(main table:not([class*="data-table"])) {
		border: 2px solid #9ca3af;
		border-collapse: collapse;
		width: 100%;
		margin: 1rem 0;
	}

	:global(.markdown table:not([class*="data-table"]) th),
	:global(.markdown table:not([class*="data-table"]) td),
	:global(main table:not([class*="data-table"]) th),
	:global(main table:not([class*="data-table"]) td) {
		border: 1px solid #d1d5db;
		padding: 8px 12px;
	}

	/* 第一行表头 & 第一列行头：文字居中加粗 */
	:global(.markdown table:not([class*="data-table"]) th),
	:global(.markdown table:not([class*="data-table"]) td:first-child),
	:global(main table:not([class*="data-table"]) th),
	:global(main table:not([class*="data-table"]) td:first-child) {
		text-align: center;
		font-weight: bold;
	}

	/* 第一行表头下边界加粗 */
	:global(.markdown table:not([class*="data-table"]) thead tr),
	:global(main table:not([class*="data-table"]) thead tr) {
		border-bottom: 2px solid #9ca3af;
	}

	/* 第一列行头右边界加粗 */
	:global(.markdown table:not([class*="data-table"]) th:first-child),
	:global(.markdown table:not([class*="data-table"]) td:first-child),
	:global(main table:not([class*="data-table"]) th:first-child),
	:global(main table:not([class*="data-table"]) td:first-child) {
		border-right: 2px solid #9ca3af;
	}

	/* 其余内容单元格左对齐 */
	:global(.markdown table:not([class*="data-table"]) td:not(:first-child)),
	:global(main table:not([class*="data-table"]) td:not(:first-child)) {
		text-align: left;
	}
</style>

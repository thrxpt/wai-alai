<script lang="ts">
	let selectedFile: File | null = null;
	let previewUrl = '';
	let grayscaleUrl = '';
	let isGrayscaleApplied = false;
	let isCopied = false;
	let canvas: HTMLCanvasElement;
	let ctx: CanvasRenderingContext2D;

	function handleFileSelect(event: Event) {
		const target = event.target as HTMLInputElement;
		const file = target.files?.[0];
		if (file) {
			processFile(file);
		} else {
			clearPreview();
		}
	}

	function handlePaste(event: ClipboardEvent) {
		const items = event.clipboardData?.items;
		if (!items) return;

		for (let i = 0; i < items.length; i++) {
			const item = items[i];
			if (item.type.startsWith('image/')) {
				event.preventDefault();
				const file = item.getAsFile();
				if (file) {
					processFile(file);
				}
				break;
			}
		}
	}

	function processFile(file: File) {
		selectedFile = file;
		const reader = new FileReader();
		reader.onload = (e) => {
			const result = e.target?.result;
			if (typeof result === 'string') {
				previewUrl = result;
				grayscaleUrl = '';
				isGrayscaleApplied = false;
				applyGrayscale();
			}
		};
		reader.readAsDataURL(file);
	}

	function applyGrayscale() {
		if (!previewUrl) return;

		const img = new Image();
		img.onload = () => {
			canvas = document.createElement('canvas');
			ctx = canvas.getContext('2d')!;

			canvas.width = img.width;
			canvas.height = img.height;

			ctx.drawImage(img, 0, 0);

			const imageData = ctx.getImageData(0, 0, canvas.width, canvas.height);
			const data = imageData.data;

			// Apply grayscale filter
			for (let i = 0; i < data.length; i += 4) {
				const gray = data[i] * 0.299 + data[i + 1] * 0.587 + data[i + 2] * 0.114;
				data[i] = gray; // red
				data[i + 1] = gray; // green
				data[i + 2] = gray; // blue
			}

			ctx.putImageData(imageData, 0, 0);

			grayscaleUrl = canvas.toDataURL('image/png');
			isGrayscaleApplied = true;
		};
		img.src = previewUrl;
	}

	function downloadImage() {
		if (!grayscaleUrl) return;

		const link = document.createElement('a');
		link.download = `grayscale_${selectedFile?.name || 'image.png'}`;
		link.href = grayscaleUrl;
		link.click();
	}

	function copyImage() {
		if (!grayscaleUrl) return;

		navigator.clipboard
			.write([
				new ClipboardItem({
					'image/png': fetch(grayscaleUrl).then((res) => res.blob())
				})
			])
			.then(() => {
				isCopied = true;
				setTimeout(() => {
					isCopied = false;
				}, 2000);
			});
	}

	function clearPreview() {
		selectedFile = null;
		previewUrl = '';
		grayscaleUrl = '';
		isGrayscaleApplied = false;
	}
</script>

<div class="mx-auto max-w-7xl p-12" onpaste={handlePaste} tabindex="0" role="button">
	<div class="mb-4 text-center">
		<h2 class="mb-1 text-2xl">เปลี่ยนรูปโปรไฟล์เป็นขาวดำ</h2>
		<p class="text-zinc-500">เลือกรูปภาพจากไฟล์หรือวางรูปภาพจากคลิปบอร์ด (Ctrl+V)</p>
	</div>

	<div class="flex justify-center">
		<input
			type="file"
			accept="image/*"
			onchange={handleFileSelect}
			class="w-full max-w-[600px] rounded-md border px-2 py-1"
		/>
	</div>

	{#if previewUrl}
		<div class="mt-4 flex flex-col items-center gap-4">
			<div class="grid grid-cols-2 gap-8">
				<div class="flex flex-col items-center">
					<h4 class="mb-2 text-zinc-500">Original</h4>
					<img src={previewUrl} alt="Original" />
				</div>

				{#if isGrayscaleApplied}
					<div class="flex flex-col items-center">
						<h4 class="mb-2 text-zinc-500">Grayscale</h4>
						<img src={grayscaleUrl} alt="Grayscale" />
					</div>
				{/if}
			</div>

			<div class="flex justify-center gap-2">
				<button
					class="font-sm w-24 cursor-pointer rounded-md border px-2 py-1"
					onclick={clearPreview}>Clear</button
				>
				{#if isGrayscaleApplied}
					<button
						class="font-sm w-24 cursor-pointer rounded-md bg-white px-2 py-1 text-black"
						onclick={downloadImage}
					>
						Download
					</button>
					<button
						class="font-sm w-24 cursor-pointer rounded-md bg-white px-2 py-1 text-black"
						onclick={copyImage}
						disabled={isCopied}
					>
						{isCopied ? 'Copied' : 'Copy'}
					</button>
				{/if}
			</div>
		</div>
	{/if}
</div>

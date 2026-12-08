<template>
	<k-form-dialog
		v-bind="$props"
		:value="values"
		@cancel="$emit('cancel')"
		@input="values = $event"
		@submit="submit"
	/>
</template>

<script>
import { h } from "vue";
import Dialog from "@/mixins/dialog.js";
import { props as FieldsProps } from "./Elements/Fields.vue";

export default {
	mixins: [Dialog, FieldsProps],
	props: {
		// eslint-disable-next-line vue/require-prop-types
		fields: {
			default: () => ({
				href: {
					label: window.panel.$t("link"),
					type: "link",
					placeholder: window.panel.$t("url.placeholder"),
					icon: "url"
				},
				title: {
					label: window.panel.$t("title"),
					type: "text",
					icon: "title"
				},
				target: {
					label: window.panel.$t("open.newWindow"),
					type: "toggle",
					text: [window.panel.$t("no"), window.panel.$t("yes")]
				},
				class: {
					label: window.panel.$t('writer-link-extended.linkClass.label').replace('{class}', window.panel.$t('writer-link-extended.linkClass')),
					type: "toggle",
					text: [window.panel.$t("no"), window.panel.$t("yes")]
				}
			})
		},
		// eslint-disable-next-line vue/require-prop-types
		size: {
			default: "medium"
		},
		// eslint-disable-next-line vue/require-prop-types
		submitButton: {
			default: () => window.panel.$t("insert")
		}
	},
	data() {
		const linkClass = window.panel.$t('writer-link-extended.linkClass');
		return {
			values: {
				href: "",
				title: null,
				...this.value,
				target: Boolean(this.value.target ?? false),
				class: this.value.class === linkClass,
			}
		};
	},
	methods: {
		submit() {
			let permalink = "/@/$1/";

			if (
				this.values.href.startsWith("page://") &&
				window.panel.language.code
			) {
				permalink = "/" + window.panel.language.code + permalink;
			}

			const href = this.values.href.replace(/(file|page):\/\//, permalink);
			const linkClass = window.panel.$t('writer-link-extended.linkClass');

			this.$emit("submit", {
					...this.values,
					href: href,
					target: this.values.target ? "_blank" : null,
					class: this.values.class
						? [linkClass, "k-writer-link-button"].join(" ")
						: null
				});
		}
	},
	render() {
		return h("k-form-dialog", {
			...this.$props,
			value: this.values,
			onCancel: () => this.$emit("cancel"),
			onInput: (values) => (this.values = values),
			onSubmit: this.submit
		});
	}
};
</script>

<style>
/* Uses a fixed helper class for panel preview styling, independent of the
   configured toto.writer-link-extended.linkClass option in config.php. */
.k-writer-input a.k-writer-link-button {
	--button-color-back: var(--menu-color-back);

	/* duplicate of k-button */
	text-decoration: none;
    position: relative;
    display: inline-flex;
    align-items: center;
    justify-content: var(--button-align);
    gap: .5rem;
    padding-inline: var(--button-padding);
    white-space: nowrap;
    line-height: 1;
    border-radius: var(--button-rounded);
    background: var(--button-color-back);
    height: var(--button-height);
    width: var(--button-width);
    color: var(--button-color-text);
    font-variant-numeric: tabular-nums;
    overflow-x: clip;
    text-align: var(--button-align);
    flex-shrink: 0;
}
</style>
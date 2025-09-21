<template>
	<div>
		<h3>Revise e confirme</h3>
		<table class="w-100 table table-light">
			<tbody>
				<tr>
					<td>Imagens (2):</td>
					<td></td>
				</tr>
				<tr>
					<td>
						<div class="form-check">
							<input class="form-check-input" type="checkbox" id="useSaldo" v-model="saldo" />
							<label class="form-check-label" for="useSaldo">Usar saldo</label>
						</div>
					</td>
					<td class="text-right">{{15.4 | numeroPreco}}</td>
				</tr>
				<tr>
					<td>Subtotal:</td>
					<td class="text-right">{{ 10 | numeroPreco }}</td>
				</tr>
			</tbody>
		</table>
	</div>
</template>

<script>
export default {
	name: "Revisar",
	data() {
		return {
			saldo: false
		};
	}
};
</script>
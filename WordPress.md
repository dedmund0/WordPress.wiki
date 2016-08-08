# Избегаем конфликта js и jQuery-кода
Перед кодом необходимо поставить `jQuery(document).ready(function($) {`
После кода необходимо закрыть "костыль" `});`

## Пример:
/*Анимация букв*/
`jQuery(document).ready(function($) {
	setInterval (function(){
		$('.slog span').eq(0).animate({marginTop:-43},500);
		setTimeout (function(){
			$('.slog span').eq(0).css({marginTop:0});
			$('.slog span').eq(0).clone().appendTo('.slog');
			$('.slog span').eq(0).remove();
			},600);
		}, 3000);
});`
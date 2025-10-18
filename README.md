/*:
 * @plugindesc Mejora el sistema de combate ATB para que la Agilidad influya en la velocidad de la barra de acción.
 * @author Jonatan Manzo
 * @target MZ
 * @help
 * AGI_Based_ATB.js
 *
 * Este plugin corrige el sistema ATB de RPG Maker MZ para que la Agilidad (AGI)
 * de un personaje determine directamente la velocidad a la que se llena
 * su barra de acción.
 *
 * Por defecto, todos los personajes llenan su barra a la misma velocidad,
 * lo que hace que la Agilidad sea un atributo casi inútil en el combate ATB.
 *
 * Con este plugin, los personajes con más Agilidad actuarán notablemente
 * más a menudo que los personajes más lentos.
 *
 * --- Parámetros ---
 *
 * Constante de Tiempo (TimeConstant):
 * Este número se usa como divisor para la agilidad. Es la clave para
 * balancear la velocidad del combate.
 * - Un valor MÁS ALTO hará que el combate sea MÁS LENTO en general.
 * - Un valor MÁS BAJO hará que el combate sea MÁS RÁPIDO en general.
 *
 * Se recomienda empezar con el valor por defecto (24000) y ajustarlo
 * según las necesidades de tu juego. Un personaje con 100 AGI tardará
 * aproximadamente 4 segundos (240 frames) en llenar su barra con este
 * valor.
 *
 * @param timeConstant
 * @text Constante de Tiempo
 * @desc El divisor para la agilidad que controla la velocidad general del combate.
 * @type number
 * @default 24000
 *
 */

(() => {
    const pluginName = "AGI_Based_ATB";
    const parameters = PluginManager.parameters(pluginName);
    const timeConstant = Number(parameters['timeConstant'] || 24000);

    /**
     * Sobreescribe la función Game_Battler.prototype.tpbRate.
     * La función original normaliza la velocidad basándose en la agilidad promedio
     * de todos los combatientes, lo que causa el problema.
     * Nuestra nueva función hace que la velocidad dependa únicamente de la
     * agilidad del combatiente individual.
     */
    Game_Battler.prototype.tpbRate = function() {
        // Usamos Math.max con 1 para evitar división por cero o valores negativos si la AGI es 0 o menos.
        const agi = Math.max(1, this.agi);
        return agi / timeConstant;
    };

})();

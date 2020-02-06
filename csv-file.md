
***
### 
# line started with "#" will be ignored
# Excel escape symbol is "\"
# KNX address will be like this: 0\/0\/1 mean: 0/0/1
# sys: homekit, mqtt, knx, iport
# type: lamp, dimm_lamp, rgb_lamp, fan, outlet, temp, hum, leak, motion,
# type: temp_ntc, term, dimm_lamp_mqtt, dimm_lamp_knx, somfy_knx,
# type short, scene, switch, blinds
# name: any name you like
# comm: knx address or mqtt topic: /wemos1/in/rele14
# stat: knx address or mqtt topic: /wemos1/out/rele14
# comm123, stat123: RGB addresses
#
sys, type, name, comm, stat, comm1, stat1, comm2, stat2, comm3, stat3
#homekit, mac, A1:B2:C3:C4,,,,,,,,

# 					ВЫКЛЮЧАТЕЛЬ СВЯЗАННЫЙ С НАГРУЗКОЙ БЕЗ HOMEKIT
# comm - управляемый элемент (реле), stat - управляющая переменная (статус выключателя). Аксессуар HomeKit - отсутствует.
mqtt, short, short1, /wemos44/in/rele16, /wemos44/out/bt2,,,,,,

#					ВЫКЛЮЧАТЕЛЬ С ДОЛГИМ НАЖАТИЕМ
# stat - управляющая переменная (статус выключателя после долгово нажатия). Аксессуар HomeKit - switch.
mqtt, switch, switch_mqtt,, /wemos12/out/bt12,,,,,,

#					ВЕНТИЛЯТОРЫ
# comm - адрес реле вентилятора, stat - cтатус реле вентилятора. Аксессуар HomeKit - fan.
mqtt, fan, fan_mqtt, /wemos5/in/rele16, /wemos5/out/rele16,,,,,,
knx, fan, fan_knx, 0/0/9, 0/0/10,,,,,,

# 					ДАТЧИК ТЕМПЕРАТУРЫ
# stat - адрес текущуй температуры. Аксессуар HomeKit - temp.
mqtt, temp, temp_mqtt,, /wemos12/out/temp5,,,,,,
mqtt, temp, temp_mqtt,, /wemos12/out/temp4,,,,,,
knx, temp, temp_knx,, 2/0/4,,,,,,

#					ДАТЧИК ВЛАЖНОСТИ
# stat - адрес текущуй влажности. Аксессуар HomeKit - humidity.
mqtt, hum, hum_mqtt,, /wemos1/out/hum4,,,,,,
knx, hum, hum_knx,, 0/0/10,,,,,,

#					ДАТЧИК УТЕЧКИ ВОДЫ
# stat - статус контакта. Аксессуар HomeKit - leak.
mqtt, leak, leak_mqtt,, /wemos1/out/bt12,,,,,,
knx, leak, leak_knx,, 0/0/10,,,,,,

#					ДАТЧИК ДВИЖЕНИЯ
# stat - статус контакта. Аксессуар HomeKit - motion.
mqtt, motion_mqtt, Коридор,, /wemos3/out/bt0,,,,,,
knx, motion_knx, Коридор,, 0/0/10,,,,,,

#					Терморегулятор
# comm - режим работы (нагрев/охлаждение) , stat - текущая температура (датчик), comm1 - уставка, stat1 - статус уставки, comm2 - команда (отопление) , stat2 - статус (отопление), comm3 - команда (охлаждение), stat3 - статус (охлаждение)
mqtt, term, term_mqtt,, /wemos1/out/temp4,,, /wemos1/in/rele16, /wemos1/out/rele16, /wemos1/in/rele14, /wemos1/out/rele14
knx, term, term_knx, 2/0/6, 2/0/4, 2/0/2, 2/0/3, 2/0/0, 2/0/1, 2/0/7, 2/0/8

#					РОЗЕТКИ
# comm - адрес реле розетки, stat - cтатус реле розетки. Аксессуар HomeKit - outlet.
mqtt, outlet, outlet_mqtt, /wemos1/in/rele14, /wemos1/out/rele14,,,,,,
knx, outlet, outlet_knx, 0/0/9, 0/0/10,,,,,,

#					ЛАМПА ВКЛ/ВЫКЛ
# comm - адрес реле светильника, stat - cтатус реле светильника. Аксессуар HomeKit - light.
mqtt, lamp, lamp_mqtt, /wemos1/in/rele14, /wemos1/out/rele14,,,,,,
knx, lamp, lamp_knx, 0/0/9, 0/0/10,,,,,,

#					ЛАМПА ДИММИРУЕМАЯ
# comm - команда диммирования 1 байт, stat - cтатус диммирования 1 байт. Аксессуар HomeKit - lighthub.
mqtt, dimm_lamp, dimm_mqtt, /wemos4/in/pwm12, /wemos4/out/pwm12,,,,,,
knx, dimm_lamp, dimm_knx, 0/4/6, 0/4/7,,,,,,

					RGB
# comm - общая команда вкл/выкл , stat - статус вкл/выкл, comm1 - уровень яркости (R), stat1 - статус яркости (R), comm2 - уровень яркости (G), stat2 - статус яркости (G), comm3 - уровень яркости (B), stat3 - статус яркости (B)
knx, rgb_lamp,rgbtest,0/2/2,0/2/3,0/5/4,0/5/5,0/5/6,0/5/7,0/5/8,0/5/9

#					Шторы
# comm - команда открыть/закрыть 1 байт, stat - cтатус открытия 1 байт, comm1 - время открытия в секундах (для KNX устройств, время открытия задается через ETS). Аксессуар HomeKit - shutters.
mqtt, blinds, shut_mqtt, /wemos7/in/shut15, /wemos7/out/shut15, 9,,,,,,
mqtt, blinds, somfy_mqtt, /wemos5/in/somfy11, /wemos5/out/somfy11, 9,,,,,,
knx, blinds, blinds_knx, 1/1/0, 1/1/1,,,,,,,
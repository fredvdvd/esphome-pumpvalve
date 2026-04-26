# esphome-pumpvalve
This is to control the pump and the valves:
1. default state is directly pumping water out of the well.
2. when autofill is enabled then we should try to use the ibc as much as possible.
3. We fill the ibc in the up container. it will overflow in the bottom container, but there is some delay in that. 
4. So when the bottom container is full. We should stop filling because we are probably already overfilling. We actually should already stop at double the distance that is left of the bottom container. So when the bottom container only has 40cm left. we should stop pumping until the top container reaches 40cm - 25 threshold = 15cm * 2 = 30cm => max threshold of 85 - 30cm = 55cm
when the bottom has reached the min or max treshold we should switch to use ibc immediatly (in autofill)
when top has reached max limit we should 30 min and then check the sensors.
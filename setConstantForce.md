## setConstantForce
**Access:** Private<br><br>
**Prototype:** bool setConstantForce(Uint32 mS, Uint16 lvl, int dir, Uint32 dly, Uint32 aLen, Uint16 aLvl, Uint32 fLen, Uint16 fLvl)<br><br>
**Parameters:** Uint32 mS, aLen, fLen and dly are times in milli Seconds. Uint16 lvl, aLvl and fLvl are effect strengths.<br><br>
**Return Value:** True if the effect successfully uploaded to the wheel controller, false otherwise.<br><br>
**Description:** The function sets and uploads LEFT and RIGHT forces to the wheel. It is called via setLeft() and setRight(). aLvl, fLvl, aLen and fLen are part of the envelope.<br><br>
**Note:** This function does not run an effect. It requires runEffect() to be called after being setting up via setLeft() and setRight(). <br><br>
**Related Functions:** setCondition(), [setConstantForce](https://github.com/18684092/Steering-Wheel-Project/wiki/setConstantForce), setPeriod(), setDamper(), setSpring(), setFriction(), setInertia(), setConditionType(), setPeriodType()<br><br>

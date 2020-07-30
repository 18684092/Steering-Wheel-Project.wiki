## CheckAttackLength
**Access:** Private


**Prototype: **bool checkAttackLength(Uint32 aLen)


**Parameters: **Uint32 aLen is time in milliseconds.


**Return Value:** Boolean true if within range, false otherwise.


**Description:** The attack length is part of the effect envelope and dictates how long it takes to go from the aLvl (attack level) to the lvl (level). Levels being the strength of the effect.


MIN_ATTACK_LENGTH >= aLen <= SDL_MAX_UINT32


**Note:** See the constant and periodic effect description. 


**Related Functions:** [checkDuration](https://github.com/18684092/Steering-Wheel-Project/wiki/checkDuration), [checkDelay](https://github.com/18684092/Steering-Wheel-Project/wiki/checkDelay), [checkAttackLength](https://github.com/18684092/Steering-Wheel-Project/wiki/checkAttackLength), [checkFadeLength](https://github.com/18684092/Steering-Wheel-Project/wiki/checkFadeLength), [checkEnvelopeTime](https://github.com/18684092/Steering-Wheel-Project/wiki/checkEnvelopeTime), [checkIterations](https://github.com/18684092/Steering-Wheel-Project/wiki/checkIterations), [checkLevel](https://github.com/18684092/Steering-Wheel-Project/wiki/checkLevel), [checkFadeLevel](https://github.com/18684092/Steering-Wheel-Project/wiki/checkFadeLevel), [checkSatLevel](https://github.com/18684092/Steering-Wheel-Project/wiki/checkSatLevel),  [checkCoEfLevel](https://github.com/18684092/Steering-Wheel-Project/wiki/checkCoEfLevel), [checkDeadband](https://github.com/18684092/Steering-Wheel-Project/wiki/checkDeadband), [checkCentre](https://github.com/18684092/Steering-Wheel-Project/wiki/checkCentre), checkAttackLevel(),  checkEffectNumber(),  checkHaptic(), checkParamsConstant(), checkParamsEnvelope(), checkParamsPeriod(),  checkParamsCondition(), checkDirection(), checkPeriodType(), checkConditionType(), checkGain()

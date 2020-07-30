# Functions
### [setConstantForce](https://github.com/18684092/Steering-Wheel-Project/wiki/setConstantForce)
### testHapticAbilitiy
### checkDuration
### checkDelay
### checkAttackLength
### checkFadeLength
### checkEnvelopeTime
### checkIterations
### checkLevel
### checkFadeLevel
### checkSatLevel
### checkCoEfLevel
### checkDeadband
### checkCentre
### checkAttackLevel
### checkEffectNumber
### checkHaptic
### checkParamsConstant
### checkParamsEnvelope
### checkParamsPeriod
### checkParamsCondition
### checkStartLevel
### checkEndLevel
### checkRampType
### checkDirection
bool checkPeriodType(unsigned int type);
bool checkConditionType(unsigned int type);
bool checkGain(int gain);
void destroyEffect(unsigned int effect);
void destroyAllEffects();
Sint16 findLeftLock();
Sint16 findRightLock();
Sint16 findJitter();
void setDir(int dir, int& left_right, int& up_down);
void setPeriodType(int type, int& sdl_type);
void setConditionType(int type, int& sdl_type);
bool setConstantForce(Uint32 mS, Uint16 lvl, int dir, Uint32 dly, Uint32 aLen, Uint16 aLvl, Uint32 fLen, Uint16 fLvl);
bool setPeriod(unsigned int type, Uint32 mS, Uint32 period, Sint16 offset, Uint16 phase, Uint16 lvl, int dir, Uint32 dly, Uint32 aLen, Uint16 aLvl, 
     Uint32 fLen, Uint16 fLvl);
bool setCondition(unsigned int type, Uint32 mS, Uint32 dly, Uint16 rSat, Uint16 lSat, Sint16 rCo, Sint16 lCo, Uint16 dead, Sint16 centre);
bool setRampForce(Uint32 mS, int dir, Uint32 dly, Sint16 start, Sint16 end, Uint32 aLen, Uint16 aLvl, Uint32 fLen, Uint16 fLvl, int type);
int setenv(const char* name, const char* value, int overwrite);
int uploadEffect();
Uint16 scaleLevel(Uint16 lvl);
void profileD(int dir);
Wheel(const std::string name, bool debug = false);
~Wheel();
bool hasSine();
bool hasConstant();
bool hasLeftRight();
bool hasTriangle();
bool hasSawUp();
bool hasSawDown();
bool hasRamp();
bool hasSpring();
bool hasDamper();
bool hasInertia();
bool hasFriction();
bool hasCustom();
bool canSetGain();
bool hasAutoCentre();
bool canGetStatus();
bool canPause();
bool hasRumble();
bool validDevice();
bool validHaptic();
int numEffectsPlaying();
void resetEffect();
bool setLeft(Uint32 mS, Uint16 lvl);
bool setRight(Uint32 mS, Uint16 lvl);
bool setLeftWithEnv(Uint32 mS, Uint16 lvl, Uint32 dly, Uint32 aLen, Uint16 aLvl, Uint32 fLen, Uint16 fLvl);
bool setRightWithEnv(Uint32 mS, Uint16 lvl, Uint32 dly, Uint32 aLen, Uint16 aLvl, Uint32 fLen, Uint16 fLvl);
bool setSine(Uint32 mS, Uint32 period, Uint16 lvl, int dir);
bool setTriangle(Uint32 mS, Uint32 period, Uint16 lvl, int dir);
bool setSawUp(Uint32 mS, Uint32 period, Uint16 lvl, int dir);
bool setSawDown(Uint32 mS, Uint32 period, Uint16 lvl, int dir);
bool setSpring(Uint32 mS, Uint32 dly, Uint16 rSat, Uint16 lSat, Sint16 rCo, Sint16 lCo, Uint16 dead = 0, Sint16 centre = 0);
bool setDamper(Uint32 mS, Uint32 dly, Uint16 rSat, Uint16 lSat, Sint16 rCo, Sint16 lCo, Uint16 dead = 0, Sint16 centre = 0);
bool setInertia(Uint32 mS, Uint32 dly, Uint16 rSat, Uint16 lSat, Sint16 rCo, Sint16 lCo, Uint16 dead = 0, Sint16 centre = 0);
bool setFriction(Uint32 mS, Uint32 dly, Uint16 rSat, Uint16 lSat, Sint16 rCo, Sint16 lCo, Uint16 dead = 0, Sint16 centre = 0);
bool setRampLeft(Uint32 mS, Sint16 start, Sint16 end);
bool setRampRight(Uint32 mS, Sint16 start, Sint16 end);
Sint16 getPosition();
Sint16 getAngle();
Sint16 calculateAngle(Sint16 position);
Sint16 calculatePosition(float angle);
bool stopEffect(int effect);
bool isEffectRunning(int effect);
bool calibrate();
bool gotoAngle(Sint16 angle, Uint16 level = NORMAL);
bool gotoAngleSlow(Sint16 angle);
bool gotoAngleFast(Sint16 angle);
bool gotoAngleFullSpeed(Sint16 angle);
void wait(Uint32 mS);
void waitNoLog(Uint32 mS);
bool runEffect(unsigned int effect, Uint32 iterations = 1);
Sint16 getJitter();
Sint16 getLeftLock();
Sint16 getRightLock();
Sint16 getCentre();
int setGain(int gain);
int getGain();
bool setMaxGain(int maxGain);
int getMaxGain();
void log(std::string msg, int place = SCREEN);
std::string getTimeStr();
Sint16 getDistance(Uint32 time = 10);
bool isStationary();
double convertLevelToForce(Uint16 lvl);
Uint16 convertForceToLevel(float force);
void profile();
Uint16 getClosestEffectLevel(int distance, int dir = LEFT);

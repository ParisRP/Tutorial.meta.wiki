> ## Qu'est-ce que le Handling.meta?
Qu'est-ce que le Handling.meta?
>Handling.meta est un fichier dans GTA V, comme dans les jeux précédents de GTA, contrôle la manipulation et la physique des véhicules. 
>Situé dans xxxx \ common \ data.

Exemples:

>Grand Theft Auto V \ mods \ update \ update.rpf \ common \ data
>Grand Theft Auto V \ mods \ update \ x64 \ dlcpacks \ mpbiker \ dlc.rpf \ common \ data
>Cela peut être utile pour les nouveaux moddeurs qui ont du mal à comprendre les paramètres.
> 
> 
> ---
> 
> # 1. Paramètres
> 
> ## 1.1. Attributs physiques
> ---
> ##### LES ÉLÉMENTS SUIVANTS REPRÉSENTENT LES PROPORTIONS PHYSIQUES DU VÉHICULE DANS LE JEU.
> ---
> ### HANDLINGNAME
> 
> Utilisé par les véhicules.meta, pour identifier la ligne de manutention du véhicule particulier.
> * Tout texte ne dépassant pas 14 caractères peut être utilisé. Les véhicules Vanilla utilisent des lettres majuscules par défaut. 
>Exemple: ADDER, DINGHY
> 
> ### fMass
> 
> Le poids du véhicule Les valeurs doivent être exprimées en kilogrammes.
> * Utilisé lorsque le véhicule entre en collision avec un autre véhicule ou un objet non statique. 
> 
> ### fInitialDragCoeff
> 
> Définit le coefficient de traînée du véhicule. Augmenter pour simuler la traînée aérodynamique.
> 
> * Valeur: 10-120
> 
> ### fPercentSubmerged
> 
> Le pourcentage de la "hauteur de flottement" du véhicule après sa chute dans l'eau, avant de sombrer.
> 
> * Par défaut - 85% pour les véhicules terrestres à la vanille. La valeur arrêtera de faire sombrer le véhicule pour qu'il flotte pendant un moment avant de couler. 
Bateaux exclus.
> Boats excluded.
> 
> * Valeur: N'importe quel pourcentage. Devrait être donné en décimal. 
> Exemple: 0,70 (70%)
> * Un numéro invalide fera couler le véhicule sans que le conducteur ne se noie.
> 
> ### vecCentreOfMassOffset
> 
> Décale le centre de gravité en mètres d’un côté à l’autre.
> 
> Valeurs:
> (0 signifie que le centre de gravité sera au centre du véhicule.)
> * X: -10,0 à 10,0. Les valeurs positives déplacent le centre de gravité vers la **droite**.
> * Y: -10,0 à 10,0. Les valeurs positives déplacent le centre de gravité vers **l'avant**.
> * Z: -10,0 à 10,0. Les valeurs positives déplacent le centre de gravité vers le **haut**. 
> 
> ### vecInertiaMultiplier
> *Je n'ai aucune idée de ce que cela signifie, si quelqu'un sait, s'il vous plaît faites le moi savoir.*
> 
> Valeurs:
> X:  -10.0 à 10.0.
> Y:  -10.0 à 10.0.
> Z:  -10.0 à 10.0.
> 
> --- 
> ## 1.2. Transmission
> ---
> Ces valeurs représentent la performance en *ligne droite* du véhicule .. 
> 
> ---
> ### fDriveBiasFront
> 
> Ceci est utilisé pour déterminer si un véhicule est à traction avant, arrière ou à quatre roues. 
> 
> Valeurs: 
> * 0.0 signifie que le véhicule est à propulsion.
> * 1.0 signifie que le véhicule est à traction avant. 
> * Toute valeur comprise entre 0,01 et 0,99 correspond au mode quatre roues motrices. 
> * 0.5 donne une force égale aux essieux avant et arrière, en 4 roues motrices parfaites.
> 
> ### nInitialDriveGears
> 
> Évidemment, cette ligne détermine le nombre de vitesses / vitesses avant que contient la transmission d'un véhicule.
> 
> Valeurs: 1 ou plus.
> 
> ### fInitialDriveForce
> Ceci modifie le calcul de la force motrice du jeu (à partir de la sortie de la transmission).
> 
> Valeurs: 0.01 - 2.0 et *plus*. 
> * 1.0 utilise le calcul de la force motrice non modifié. 
> * Des valeurs inférieures à 1.0 donneront au véhicule moins de force motrice. 
> * Les valeurs supérieures à 1.0 produiront plus de force motrice. 
> 
> ### fDriveInertia
> Décrit à quelle vitesse un moteur va tourner. 
> 
> Valeurs: 0.01 - 2.0. 
> * La valeur par défaut est 1.0 (ou aucune modification de l'intertia du lecteur). 
> * Plus grandes valeurs = Redline plus rapide (vitesse maximale du moteur) 
> 
> ### fClutchChangeRateScaleUpShift
> Multiplicateur de vitesse d'embrayage lors des changements de rapports. 
> * Plus grand nombre = changements plus rapides.
> 
> ### fClutchChangeRateScaleDownShift
> CMultiplicateur de vitesse d'embrayage en **rétrogradation**.
> 
> * Plus grand nombre = changements plus rapides.
> ### InitialDriveMaxFlatVel
> 
> Cela détermine la vitesse du véhicule à la ligne rouge dans la vitesse supérieure (*pas le spectacle*). 
> 
> **Le réglage de cette valeur NE GARANTIT PAS que le véhicule atteindra la vitesse donnée.** 
> * Multipliez le nombre dans le fichier par 0-82 pour obtenir la vitesse en mph.. 
> * Multipliez par 1,32 pour obtenir la vitesse en km/h.
> 
> Valeurs: 0.00 et plus.
> 
> ### fBrakeForce
> Un évident. Multiplie le calcul de décélération du jeu. 
> * Plus grand nombre = freinage plus difficile.
> 
> Valeurs: 0.01 - 2.0 et plus. 
> * 1.0 utilise le calcul de la force de freinage non modifié.
> 
> ### fBrakeBiasFront
> Cette ligne contrôle la répartition de la force de freinage entre les essieux avant et arrière.
> 
> Valeurs: 
> similaire à fDriveBiasFront, 
> * 0.0 signifie que l'essieu arrière ne reçoit que la force de freinage. 
> * 1.0 signifie que l'essieu avant ne reçoit que la force de freinage. 
> * 0.5 donne aux deux essieux une force de freinage égale. 
> * Des valeurs comprises entre 0,01 et 0,49 signifient que l'essieu arrière recevra plus de force de freinage.
> * Des valeurs comprises entre 0,51 et 0,99 signifient que les essieux avant recevront plus de force de freinage que les essieux arrière.
> 
> ### fHandBrakeForce
> Un autre évident. Puissance de freinage du frein à main. 
> * Plus grand nombre = freinage plus difficile. 
> Valeurs: 0.0 ou plus.
> 
> ### fSteeringLock
> Cela multiplie le calcul du jeu de **l' angle de la roue directrice** qui tourne à plein tour. 
> Le verrouillage de la direction est directement lié à la direction excessive ou insuffisante.
> 
> Valeurs:  
>  0.01 et plus. 
> * Les valeurs comprises entre 0,1 et 0,2 simuleront un **empattement long**. 
> * Les valeurs autour de 0,75 et au-dessus deviendront extrêmement rapides. Des valeurs plus élevées entraîneront une rotation facile du véhicule.
> 
> ## 1.3. Traction des roues
> ---
> Les attributs suivants décrivent le comportement du véhicule dans les virages, les accélérations et les décélérations, etc.
> 
> ---
> 
> ### fTractionCurveMax
> 
> Prise en virage du véhicule comme multiplicateur du frottement à la surface du pneu.
> 
> #### fTractionCurveMin
> 
> Accélération / freinage du véhicule comme multiplicateur du frottement à la surface du pneu.
> 
> ### fTractionCurveLateral
> Forme de la courbe de traction latérale.
> 
> ### fTractionSpringDeltaMax
> Cette valeur détermine à quelle distance **au-dessus du sol** la voiture **perdra de la traction.**
> 
> ### fLowSpeedTractionLossMult
> Combien de traction est réduite à basse vitesse. 
> * 0.0 signifie traction normale. Il affecte principalement l’épuisement des voitures lors de l’application de gaz (W/UP).. 
> * Une valeur décroissante entraînera moins d'épuisement professionnel, moins de glissement au démarrage. 
> * Une valeur plus élevée provoquera plus d'épuisement professionnel.
> 
> ### fCamberStiffnesss
> Cette valeur modifie l'adhérence de la voiture lorsque vous **dérivez**. 
> * Plus de 0 font glisser la voiture sur le même angle que vous dérivez. 
> * Moins de 0 rend votre voiture survireuse. 
> **Il n'est pas recommandé de la modifier pour une meilleure adhérence**
> 
> ### fTractionBiasFront
> Détermine la répartition de la traction de l'avant vers l'arrière.
> 
> Valeurs: 0,01 - 0,99. 
> * 0,01 = seul l'essieu arrière a une traction. 
> * 0,99 = seul l'essieu avant a une traction. 
> * 0,5 = les deux essieux ont une traction égale. 
> * Si vous entrez une valeur de 0,0 ou 1,0, le véhicule n'aura aucune traction.
> 
> ### fTractionLossMult
> Affecte la quantité d'adhérence modifiée lors de la conduite sur de l'asphalte et de la boue 
> * Des valeurs plus élevées rendent la voiture moins réactive et encline à glisser.
> 
> ## 1.4. Suspension
> ---
> Les attributs suivants déterminent le système de ressorts et d’amortisseurs d’un véhicule. 
> 
> ---
> 
> ### fSuspensionForce
> Affecte la force de la suspension.
> 1 / (Force × Wheels) = Limite inférieure pour une force nulle en pleine extension.
> 
> ### fSuspensionCompDamp
> 
> Amortissement lors de la compression de la jambe de force.
> 
> * Plus grandes valeurs = plus rigide.
> 
> ### fSuspensionReboundDamp
> Amortissement lors du rebond de la jambe de force. 
> *  Plus grandes valeurs = plus rigide.
> 
> *Qu'est-ce que c'est que ça? Lisez [this](https://en.wikipedia.org/wiki/Shock_absorber) et [this](https://en.wikipedia.org/wiki/Suspension_(vehicle)) et peut-être [this](https://en.wikipedia.org/wiki/Strut).*
> 
> ### fSuspensionUpperLimit 
> ##### et 
> ### fSuspensionLowerLimit
> 
> * Limite visuelle de la distance entre les roues et leur position d'origine.
> 
> ### fSuspensionRaise
> Le montant que la suspension soulève le corps des roues. 
> 
> ### fSuspensionBiasFront
> 
> Cette valeur détermine quelle suspension est la **plus forte**, avant ou arrière. 
> * Si la valeur est supérieure à 0,50 alors l'avant est plus raide, quand en dessous, l'arrière est plus raide.
> 
> ### fAntiRollBarForce
> 
> Plus grand nombre = moins de roulis.
> 
> ### fAntiRollBarBiasFront
> Le biais entre l'avant et l'arrière pour la barre anti-roulis
> 
> * 0 = avant 
> * 1 = arrière
> 
> ### fRollCentreHeightFront
>  
> * Plus grand nombre = moins de rollovers.
> 
> Valeurs: (Recommandé) -0.15 à 0.15.
> 
> ### fRollCentreHeightRear
> Cette valeur modifie la transmission du poids lors d'une accélération entre l'avant et l'arrière. *haute valeur positive peut rendre votre voiture capable de faire des wheelies.* 
> * Plus grand nombre = moins de rollovers.
> 
> Valeurs: (Recommandé) -0.15 à 0.15.
> 
> 1.5 Dommages.
> ---
> 
> ### fCollisionDamageMult
> Multiplie le calcul des dommages causés au véhicule par collision.
> 
> 
> ### fWeaponDamageMult
> Multiplie le calcul des dommages causés au véhicule par les armes.
> 
> 
> ### fDeformationDamageMult
> Multiplie le calcul des dégâts de déformation du jeu.
> 
> ### fEngineDamageMult
> Multiplie le calcul des dommages causés au moteur par le jeu, provoquant une explosion ou une panne moteur.
> 
> * Valeurs pour les quatre ci-dessus: 0.0 - 10.0.
> 
> ### fPetrolTankVolume
> 
> Quantité d'essence qui coulera après avoir endommagé le réservoir d'un véhicule.
> 
> ### fOilVolume
> 
> Quantité d'huile. 
> 
> ## 1.6. Divers.
> ---
> 
> ### fSeatOffsetDistX
> 
> 
> Value: Driver > passenger
> ### fSeatOffsetDistY
> 
> Value: Trunk > hood
> ### fSeatOffsetDistZ
> 
> Value: Undercarriage > roof
> 
> ### nMonetaryValue
> Not sure.
> 
> ### strModelFlags
> 
> The following are written in HEX. 
> Rightmost digit is the first one.
> 
> Example:
> <strModelFlags>20840018</strModelFlags>
> 
> Digit | 1 | 2| 4| 8
> --- | --- | --- | --- | ---
> 1st | IS_VAN | IS_BUS | IS_LOW | IS_BIG
> 2nd | ABS_STD | ABS_OPTION | ABS_ALT_STD |  ABS_ALT_OPTION
> 3rd | NO_DOORS | TANDEM_SEATS | SIT_IN_BOAT | HAS_TRACKS
> 4th  | NO_EXHAUST | DOUBLE_EXHAUST | NO1FPS_LOOK_BEHIND | CAN_ENTER_IF_NO_DOOR
> 5th | AXLE_F_TORSION | AXLE_F_SOLID | AXLE_F_MCPHERSON | ATTACH_PED_TO_BODYSHELL
> 6th | AXLE_R_TORSION |  AXLE_R_SOLID | AXLE_R_MCPHERSON | DONT_FORCE_GRND_CLEARANCE
> 7th | DONT_RENDER_STEER | NO_WHEEL_BURST | INDESTRUCTIBLE | DOUBLE_FRONT_WHEELS
> 8th  | RC | DOUBLE_RWHEELS | MF_NO_WHEEL_BREAK | IS_HATCHBACK
> 
> ### strHandlingFlags
> The following are written in HEX. 
> Rightmost digit is the first one.
> Example: <strHandlingFlags>400000</strHandlingFlags>
> 
> Digit | 1 | 2| 4| 8
> --- | --- | --- | --- | ---
> 1st |  SMOOTH_COMPRESN | REDUCED_MOD_MASS |  | 
> 2nd  | NO_HANDBRAKE | STEER_REARWHEELS | HB_REARWHEEL_STEER | STEER_ALL_WHEELS
> 3rd | FREEWHEEL_NO_GAS | NO_REVERSE |  |  STEER NO WHEELS
> 4th | CVT | ALT_EXT_WHEEL_BOUNDS_BEH | DONT_RAISE_BOUNDS_AT_SPEED | 
> 5th | LESS_SNOW_SINK | TYRES_CAN_CLI |  | 
> 6th | OFFROAD_ABILITY | OFFROAD_ABILITY2 |  HF_TYRES_RAISE_SIDE_IMPACT_THRESHOLD | 
> 7th | ENABLE_LEAN | HEAVYARMOUR |  | ARMOURED
> 8th  | SELF_RIGHTING_IN_WATER | IMPROVED_RIGHTING_FORCE
> 
> ### strDamageFlags
> 
> Mentioned doors will be unbreakable.
> The following are written in HEX. 
> Rightmost digit is the first one.
> 
> Example: <strDamageFlags>20</strDamageFlags>
> 
> Digit | 1 | 2| 4| 5
> --- | --- | --- | --- | ---
> 1st | DRIVER_SIDE_FRONT_DOOR | DRIVER_SIDE_REAR_DOOR | DRIVER_PASSENGER_SIDE_FRONT_DOOR | DRIVER_PASSENGER_SIDE_REAR_DOOR
> 2st  | BONNET | BOOT |  |  | 
> 
> ### AIHandling
> 
> There are 4 profiles, which AI use when driving the vehicle.
> 
> * AVERAGE
> * CRAP
> * TRUCK
> * SPORTS_CAR
> ---
> 
> # 2. SubHandlingData
> 
> Use 3 different sub handling data items. Set type to "NULL", to leave items blank.
> 
> Example of a vehicle with no SubHandlingData:
> 
> <SubHandlingData>
>         <Item type="NULL" />
>         <Item type="NULL" />
>         <Item type="NULL" />
>       </SubHandlingData>
> 
> ### 2.1. CBoatHandlingData
> 
> I don't know what *all* these lines represent, I'll add the description when I found it.
> 
> #### fBoxFrontMult
> #### fBoxRearMult
> #### fBoxSideMult
> #### fSampleTop
> #### fSampleBottom
> #### fAquaplaneForce
> #### fAquaplanePushWaterMult
> #### fAquaplanePushWaterCap
> #### fAquaplanePushWaterApply
> #### fRudderForce
> #### fRudderOffsetSubmerge
> * Vertical offset of the propeller from bone when determining if submerged or not.
> #### fRudderOffsetForce
> * The vertical offset of the propeller from bone when force applied.
> 
> #### fRudderOffsetForceZMult
> #### fWaveAudioMult
> #### vecMoveResistance
> #### vecTurnResistance
> #### fLook_L_R_CamHeight
> #### fDragCoefficient
> #### fKeelSphereSize
> #### fPropRadius
> #### fLowLodAngOffset
> * The angular offset from vertical when boat sits on calm water.
> 
> #### fLowLodDraughtOffset
> #### fImpellerOffset
> #### fImpellerForceMult
> #### fDinghySphereBuoyConst
> #### fProwRaiseMult
> #### fDeepWaterSampleBuoyancyMult
> 
> ### 2.2. CBikeHandlingData
> 
> #### fLeanFwdCOMMult
> #### fLeanFwdForceMult
> #### fLeanBakCOMMult
> #### fLeanBakForceMult
> #### fMaxBankAngle
> #### fFullAnimAngle
> #### fDesLeanReturnFrac
> #### fStickLeanMult
> #### fBrakingStabilityMult
> #### fInAirSteerMult
> #### fWheelieBalancePoint
> #### fStoppieBalancePoint
> #### fWheelieSteerMult
> #### fRearBalanceMult
> #### fFrontBalanceMult
> #### fBikeGroundSideFrictionMult
> #### fBikeWheelGroundSideFrictionMult
> #### fBikeOnStandLeanAngle
> #### fBikeOnStandSteerAngle
> #### fJumpForce
> 
> ### 2.3. CFlyingHandlingData
> 
> Used for aircraft that use multiple flight modes.
> Example: Hydra.
> 
> #### fThrust
> The power of the engines. 
> * The higher the value, the faster aircraft will be.
> 
> #### fThrustFallOff
> * How much time it takes for engine to go idle.
> 
> #### fThrustVectoring
> #### fYawMult
> #### fYawStabilise
> #### fSideSlipMult
> * Side rudder force.
> 
> #### fRollMult
> #### fRollStabilise
> #### fPitchMult
> #### fPitchStabilise
> #### fFormLiftMult
> * Base lift factor that’s independent from wing’s attack angle.
> 
> #### fAttackLiftMult
> * Lift factor of the wing’s attack angle while rising.
> 
> #### fAttackDiveMult
> * Lift factor of the wing’s attack angle while diving.
> 
> #### fGearDownDragV
> #### fGearDownLiftMult
> #### fWindMult
> * Wind influence.
> 
> #### fMoveRes
> #### vecTurnRes
> #### vecSpeedRes
> #### fGearDoorFrontOpen
> #### fGearDoorRearOpen
> #### fGearDoorRearOpen2
> #### fGearDoorRearMOpen
> #### fTurublenceMagnitudeMax
> * Maximum turbulence magnitude of Sine wave motion simulation.
> 
> #### fTurublenceForceMulti
> * Multiplier of Turbulence vertical force.
> 
> #### fTurublenceRollTorqueMulti
> * Multiplier of Turbulence y axis force.
> 
> #### fTurublencePitchTorqueMulti
> * Multiplier of Turbulence x axis force.
> 
> #### fBodyDamageControlEffectMult
> * Control noise factor contributed from plane damage.
> 
> #### fInputSensitivityForDifficulty
> * Control noise factor contributed from pilot driving skills.
> 
> #### fOnGroundYawBoostSpeedPeak
> #### fOnGroundYawBoostSpeedCap
> #### fEngineOffGlideMulti
> #### fSubmergeLevelToPullHeliUnderwater
> ---
> #### handlingType
> 
> * HANDLING_TYPE_FLYING - Normal Flying method of an aircraft.
> * HANDLING_TYPE_VERTICAL_FLYING - VTOL mode.
> 
> ### 2.4. CVehicleWeaponHandlingData
> ---
> Up to 3 weapons usable per vehicle. *(Confirmation needed)*
> Vehicle Weapon name available **weapons.meta**.
> The following is a list of available weapons.
> 
> *The description needs confirmation.*
> 
> Weapon | Description
> --- | ---
> VEHICLE_WEAPON_TANK | The main cannon used in The Rhino.
> VEHICLE_WEAPON_SPACE_ROCKET | 
> VEHICLE_WEAPON_PLANE_ROCKET  | 
> VEHICLE_WEAPON_PLAYER_LASER  | The Lazer's cannons.
> VEHICLE_WEAPON_ENEMY_LASER  | Missiles used in NPC Lazers?
> VEHICLE_WEAPON_PLAYER_BULLET  | 
> VEHICLE_WEAPON_PLAYER_BUZZARD  | 
> VEHICLE_WEAPON_PLAYER_HUNTER | 
> VEHICLE_WEAPON_PLAYER_LAZER | 
> VEHICLE_WEAPON_SEARCHLIGHT | The searchlight in Police Maverick, Buzzard and some other Helicopters. 
> VEHICLE_WEAPON_WATER_CANNON | Used in the Fire Truck.
> VEHICLE_WEAPON_RADAR | The Radar in boats?
> VEHICLE_WEAPON_DUNE | 
> VEHICLE_WEAPON_NOSE_TURRET_VALKYRIE | The turret in the nose of the Valkyrie.
> VEHICLE_WEAPON_TURRET_VALKYRIE | 
> VEHICLE_WEAPON_TURRET_TECHNICAL | Technical's turret.
> VEHICLE_WEAPON_PLAYER_SAVAGE | 
> VEHICLE_WEAPON_TURRET_INSURGENT | The turret of Insurgent Pick-Up.
> 
> ### WeaponSeats
> The seat number that controls the weapon. 
> Use 0 there's no weapon set.
> 
> Values: 0 - 8. 
> 0 is the driver's seat.
> 
> #### fTurretSpeed 
> * Firing speed of the turret.
> #### fTurretPitchMin
> #### fTurretPitchMax
> #### fTurretCamPitchMin
> #### fTurretCamPitchMax
> #### fBulletVelocityForGravity
> #### fTurretPitchForwardMin
> #### fUvAnimationMult
> #### fMiscGadgetVar
> #### fWheelImpactOffset
> 
> ### 2.5. CSubmarineHandlingData
> ---
> Controls the Submersible Handling. 
> 
> #### fPitchMult
> #### fPitchAngle
> #### fYawMult
> #### fDiveSpeed
> #### fRollMult
> #### fRollStab
> #### vTurnRes
> #### fMoveResXY
> #### fMoveResZ
> 
> ### 2.6. CTrailerHandlingData
> ---
> Handling of the Trailers.
> 
> #### fAttachLimitPitch
> #### fAttachLimitRoll
> #### fAttachLimitYaw
> #### fUprightSpringConstant
> #### fUprightDampingConstant
> #### fAttachedMaxDistance
> #### fAttachedMaxPenetration
> #### fAttachRaiseZ
> #### fPosConstraintMassRatio
> * Make trailer appear either heavier or lighter than the towing vehicle without changing the real mass.
> 
> ### 2.7. CCarHandlingData
> ---
> #### fBackEndPopUpCarImpulseMult
> #### fBackEndPopUpBuildingImpulseMult
> #### fBackEndPopUpMaxDeltaSpeed
> 
> ### 2.8. CBaseSubHandlingData
> ---
> 
> Used by the Light Rail Vehicle.
> 
> ### 2.9. CSeaPlaneHandlingData
> 
> Dodo's handling.
> 
> #### fLeftPontoonComponentId
> #### fRightPontoonComponentId
> #### fPontoonBuoyConst
> #### fPontoonSampleSizeFront
> #### fPontoonSampleSizeMiddle
> #### fPontoonSampleSizeRear
> #### fPontoonLengthFractionForSamples
> #### fPontoonDragCoefficient
> #### fPontoonVerticalDampingCoefficientUp
> #### fPontoonVerticalDampingCoefficientDown
> #### fKeelSphereSize
> ---
> ---
> #### fWeaponDamageScaledToVehHealthMult
> * Used by the Rhino.
> ---
> ---
> ### This thread is not 100% completed. Please help me in completing it.
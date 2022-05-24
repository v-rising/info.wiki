Type: ClockHUDSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClockHUDSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.UI.UIDataSystem existingSystem = world.GetExistingSystem<ProjectM.UI.UIDataSystem>()
		this._UIDataSystem = existingSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClockHUDSystem
	System.Void OnStartRunning()

		Unity.Entities.World world = base.World

		ProjectM.CollisionSystem existingSystem = world.GetExistingSystem<ProjectM.CollisionSystem>()
		this._CollisionSystem = existingSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClockHUDSystem
	System.Void OnDestroy()
		ProjectM.UI.ClockHUDParent _ClockParent = this._ClockParent
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_ClockParent, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.ClockHUDParent _ClockParent2 = this._ClockParent

		    UnityEngine.GameObject gameObject = _ClockParent2.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClockHUDSystem
	System.Void OnUpdate()
		ulong local1 = 0
		ulong local2 = 0
		System.Int32 96 = 96

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean != False)
		    ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		    ProjectM.UI.UIDataSystem/UIComponents uIComponents = _UIDataSystem.UI

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality()

		    if (boolean2 != False)
                goto INSN_181101A58
            endif
		    ProjectM.UI.UIDataSystem _UIDataSystem2 = this._UIDataSystem
		    ProjectM.UI.UIDataSystem/UIComponents uIComponents2 = _UIDataSystem2.UI
		      = uIComponents2.
		      = uIComponents2.

		    ProjectM.UI.ClockHUDParent clockHUDParent = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.ClockHUDParent>()
		    this._ClockParent = clockHUDParent
		endif
        
		ulong local17 = 0

		System.Int64 workingSet = System.Environment.WorkingSet

		System.Boolean boolean3 = base.HasSingleton<ProjectM.Network.LocalCharacter>()

		if (boolean3 == False)
            goto INSN_181100E7C
        endif

		Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		INSN_181100E7C:
		ulong local23 = 0

		System.Int64 workingSet2 = System.Environment.WorkingSet

		[instruction error - managed method being called is null]
		ulong local26 = 0

		if (workingSet2 != constant45)
            goto INSN_181100EBD
        endif
		  = singletonEntity.

		INSN_181100EBD:

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Transforms.Translation componentData = .GetComponentData<Unity.Transforms.Translation>()
		  = componentData.

		Unity.Physics.RaycastInput ray = ProjectM.Physics.Raycasting.GetRay()
		  = ray.
		  = ray.
		  = ray.

		System.Boolean boolean4 = base.HasSingleton<ProjectM.ServerTime>()

		if (boolean4 == False)
            goto INSN_181101011
        endif

		ProjectM.ServerTime singleton = .GetSingleton<ProjectM.ServerTime>()

		INSN_181101011:
		ProjectM.CollisionSystem _CollisionSystem = this._CollisionSystem

		System.Boolean boolean5 = ProjectM.Physics.Raycasting.RunSingle()

		if (boolean5 == False)
            goto INSN_181101425
        endif
		ulong local44 = 0

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		System.Boolean boolean6 = .HasComponent<ProjectM.CastleBuilding.CastleHeartConnection>(local44) //(Entity entity)

		if (boolean6 == False)
            goto INSN_181101425
        endif

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		ProjectM.CastleBuilding.CastleHeartConnection componentData2 = .GetComponentData<ProjectM.CastleBuilding.CastleHeartConnection>()
		  = componentData2.

		Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()
		ulong local52 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (syncedEntityOrNull == 0)
            goto INSN_181101425
        endif

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		System.Boolean boolean7 = .HasComponent<ProjectM.CastleBuilding.CastleHeart>(syncedEntityOrNull) //(Entity entity)

		if (boolean7 == False)
            goto INSN_181101425
        endif

		Unity.Entities.EntityManager entityManager5 = base.EntityManager

		System.Boolean boolean8 = .HasComponent<ProjectM.Pylonstation>(syncedEntityOrNull) //(Entity entity)

		if (boolean8 == False)
            goto INSN_181101425
        endif

		Unity.Entities.EntityManager entityManager6 = base.EntityManager

		ProjectM.CastleBuilding.CastleHeart componentData3 = .GetComponentData<ProjectM.CastleBuilding.CastleHeart>()

		Unity.Entities.EntityManager entityManager7 = base.EntityManager

		ProjectM.Pylonstation componentData4 = this.GetComponentData<ProjectM.Pylonstation>()
		ulong local66 = 0
		  = componentData4.

		if (local66 > local26)
            goto INSN_181101742
        endif

		if (constant90 > local26)
            goto INSN_18110168E
        endif
		ulong local71 = 0
		  = componentData4.

		[instruction error - managed method being called is null]
		ulong local76 = 0
		ProjectM.PrefabGUID local77 = componentData4.CurrentRecipeGuid

		[instruction error - managed method being called is null]

		if (componentData4 != 0)
            goto INSN_181101651
        endif

		System.Boolean isProcessing = local71.IsProcessing

		if (isProcessing == False)
            goto INSN_181101425
        endif
		  = local80 * local76
		System.Int32 0 = 0
		 += 0
		System.Int64 local81 = 0 * 0x5A0
		local76 -= local81
		 += local76
		System.UInt64 local84 = (System.UInt64) local76 / 60
		local84 += local84
		 += local76
		System.UInt64 local85 = (System.UInt64) local76 / 60
		local85 += local85
		System.Int64 local86 = local85 * 60
		local76 -= local86

		System.String string = local84.ToString()

		System.String string2 = local84.ToString()

		System.String string3 = System.String.Concat(string, "h ", string2, "m") //(String str0, String str1, String str2, String str3)

		if (0 != 0)
            goto INSN_181101422
        endif
		  = string.
		System.Int64 local92 = 1
		  = string.
		StunLocalization.LocalizedKeyValue[] local93 = new StunLocalization.LocalizedKeyValue[1]

		StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		local93[0] = constant111
		local93[0] = local97
		local93[0] = local98
		local93[0] = local99

		.Set()
		System.Int64 local102 = 1

		INSN_181101422:
		ulong local103 = 0

		INSN_181101425:

		StunShared.UI.Evaluateable/State state = .Evaluate(local102) //(Boolean show)
		ulong local106 = 0
		ProjectM.UI.UIDataSystem _UIDataSystem3 = this._UIDataSystem

		if ( == local106)
            goto INSN_181101526
        endif

		T value = .Value
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		System.Single timeSinceDayStart = .TimeSinceDayStart

		System.Boolean isBloodMoonDay = .IsBloodMoonDay()

		INSN_181101526:
		StunLocalization.LocalizedKeyValue local114 = local93[14]
		StunLocalization.LocalizedKeyValue local116 = local93[14]
		ulong local117 = 0
		ulong local118 = 0
		StunLocalization.LocalizedKeyValue local119 = local93[14]

		if (local118 >= local119.FloatValue)
            goto INSN_181101907
        endif
		StunLocalization.LocalizedKeyValue local120 = local93[14]
		System.Int32 0 = 0
		ulong local121 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		System.String format = local120.IntValue.Format

		if (local117 >= local103)
            goto INSN_1811017E1
        endif
		  = format.

		INSN_181101651:
		  = format.
		  = format.

		local121.Set()

		INSN_18110168E:
		System.Int64 local125 = 1
		  = format.
		  = format.
		StunLocalization.LocalizedKeyValue[] local126 = new StunLocalization.LocalizedKeyValue[1]

		System.String timeString = StunShared.UI.UIHelper.GetTimeString(0x3F800000) //(Single timeLeft)

		StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create()
		local126[0] = constant144
		local126[0] = local132
		local126[0] = local133
		local126[0] = local134

		local117.Set()
		System.Int64 local137 = 1

		INSN_181101742:
		System.Int64 local138 = 1
		  = localizedKeyValue2.
		  = localizedKeyValue2.
		StunLocalization.LocalizedKeyValue[] local139 = new StunLocalization.LocalizedKeyValue[1]

		System.String timeString2 = StunShared.UI.UIHelper.GetTimeString(0x3F800000) //(Single timeLeft)

		StunLocalization.LocalizedKeyValue localizedKeyValue3 = StunLocalization.LocalizedKeyValue.Create()
		local139[0] = constant152
		local139[0] = local145
		System.String format2 = localizedKeyValue3.FloatValue.Format
		local139[0] = format2
		local139[0] = local147

		INSN_1811017E1:

		if (local137 == 0)
            goto INSN_1811017F5
        endif
		  = localizedKeyValue3.

		INSN_1811017F5:
		  = localizedKeyValue3.

		.SetColor()
		  = localizedKeyValue3.
		  = local118.
		  = localizedKeyValue3.

		if (local117 >= local103)
            goto INSN_1811018B7
        endif
		  = localizedKeyValue3.

		INSN_1811018B7:

		if (local137 == 0)
            goto INSN_1811018CE
        endif
		  = localizedKeyValue3.

		INSN_1811018CE:
		  = localizedKeyValue3.

		localizedKeyValue3.SetFontMaterial(local118) //(Material material)
		local117 += 1

		INSN_181101907:
		StunLocalization.LocalizedKeyValue local151 = local139[2]

		if (local137 == 0)
            goto INSN_181101916
        endif
		StunLocalization.LocalizedKeyValue local152 = local139[5]

		INSN_181101916:
		StunLocalization.LocalizedKeyValue local153 = local139[3]

		[instruction error - managed method being called is null]
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		StunLocalization.FloatValue floatValue = local151.FloatValue
		floatValue += floatValue
		System.Single local156 =  * 360

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Euler(0x3F800000, local26, local26) //(Single x, Single y, Single z)

		local139.set_localRotation()
		  = quaternion.

		if (0x3F800000 >= timeSinceDayStart)
            goto INSN_181101B20
        endif

		if (local26 > timeSinceDayStart)
            goto INSN_181101AEE
        endif

		if (timeSinceDayStart > 0x3F800000)
            goto INSN_181101ABC
        endif
		  = quaternion.
		System.Int64 local161 = 1

		local139.Evaluate(0x3F800000, local161) //(Single t, Boolean invokeEventCallbacks)

		INSN_181101A58:
		return

		INSN_181101ABC:
		  = quaternion.
		System.Single local162 =  * 0.5

		INSN_181101AEE:
		  = quaternion.
		System.Single local163 = local162 * 0.5

		INSN_181101B20:

		if (local26 > 0x3F800000)
            goto INSN_181101B7D
        endif

		if (0x3F800000 > constant196)
            goto INSN_181101B50
        endif
		  = quaternion.

		INSN_181101B50:
		  = quaternion.
		System.Single local164 =  * 0.5

		INSN_181101B7D:
		  = quaternion.
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClockHUDSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClockHUDSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalCharacter>()
		local2[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalCharacter_7 = constant13
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServerTime>()
		local5[0] = componentType2

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_ServerTime_8 = constant19
		return
		throw new System.NullReferenceException()



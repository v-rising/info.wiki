Type: ClockHUDSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClockHUDSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.UI.UIDataSystem existingSystem = world.GetExistingSystem<ProjectM.UI.UIDataSystem>()
		this._UIDataSystem = existingSystem
		ulong local4 = 0
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		this._CachedTeamsChecked = local4
		return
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
        

		.Dispose()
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
                goto INSN_1829A8F8B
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
            goto INSN_1829A834C
        endif

		Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		INSN_1829A834C:
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _CachedTeamsChecked = this._CachedTeamsChecked

		ProjectM.TeamCheckerMain teamCheckerMain = ProjectM.TeamCheckerMain.Create()
		ulong local26 = 0
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = teamCheckerMain._TeamsChecked

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		ulong local29 = 0

		if (teamCheckerMain != 0)
            goto INSN_1829A83BA
        endif
		  = singletonEntity.

		INSN_1829A83BA:

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Transforms.Translation componentData = .GetComponentData<Unity.Transforms.Translation>()
		  = componentData.

		Unity.Physics.RaycastInput ray = ProjectM.Physics.Raycasting.GetRay()
		  = ray.
		  = ray.
		  = ray.

		System.Boolean boolean4 = base.HasSingleton<ProjectM.ServerTime>()

		if (boolean4 == False)
            goto INSN_1829A850E
        endif

		ProjectM.ServerTime singleton = .GetSingleton<ProjectM.ServerTime>()

		INSN_1829A850E:
		ProjectM.CollisionSystem _CollisionSystem = this._CollisionSystem

		System.Boolean boolean5 = ProjectM.Physics.Raycasting.RunSingle()

		if (boolean5 == False)
            goto INSN_1829A897F
        endif
		ulong local47 = 0

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		System.Boolean boolean6 = .HasComponent<ProjectM.CastleBuilding.CastleHeartConnection>(local47) //(Entity entity)

		if (boolean6 == False)
            goto INSN_1829A897F
        endif

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		ProjectM.CastleBuilding.CastleHeartConnection componentData2 = .GetComponentData<ProjectM.CastleBuilding.CastleHeartConnection>()
		  = componentData2.

		Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()
		ulong local55 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (syncedEntityOrNull == 0)
            goto INSN_1829A897F
        endif

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		System.Boolean boolean7 = .HasComponent<ProjectM.CastleBuilding.CastleHeart>(syncedEntityOrNull) //(Entity entity)

		if (boolean7 == False)
            goto INSN_1829A897F
        endif

		Unity.Entities.EntityManager entityManager5 = base.EntityManager

		System.Boolean boolean8 = .HasComponent<ProjectM.Pylonstation>(syncedEntityOrNull) //(Entity entity)

		if (boolean8 == False)
            goto INSN_1829A897F
        endif

		Unity.Entities.EntityManager entityManager6 = base.EntityManager

		ProjectM.CastleBuilding.CastleHeart componentData3 = .GetComponentData<ProjectM.CastleBuilding.CastleHeart>()

		Unity.Entities.EntityManager entityManager7 = base.EntityManager

		ProjectM.Pylonstation componentData4 = this.GetComponentData<ProjectM.Pylonstation>()
		ulong local69 = 0
		  = componentData4.

		if (local69 > local29)
            goto INSN_1829A8C75
        endif

		if (constant92 > local29)
            goto INSN_1829A8BC1
        endif
		ulong local74 = 0
		System.Int32 minutesRemaining = componentData4.MinutesRemaining
		  = componentData4.

		[instruction error - managed method being called is null]
		ProjectM.PrefabGUID local80 = componentData4.CurrentRecipeGuid

		[instruction error - managed method being called is null]

		if (componentData4 == 0)
            goto INSN_1829A87FC
        endif

		System.Boolean isAllies = local74.IsAllies(singletonEntity, syncedEntityOrNull) //(Entity selfEntity, Entity targetEntity)

		if (isAllies == False)
            goto INSN_1829A87FC
        endif
		  = isAllies.
		  = isAllies.

		local74.Set()

		INSN_1829A87FC:

		System.Boolean isProcessing = local74.IsProcessing

		if (isProcessing == False)
            goto INSN_1829A897F
        endif

		System.Boolean isAllies2 = local74.IsAllies(singletonEntity, syncedEntityOrNull) //(Entity selfEntity, Entity targetEntity)

		if (isAllies2 == False)
            goto INSN_1829A897F
        endif
		  = local89 * syncedEntityOrNull
		System.Int32 local90 = syncedEntityOrNull.Index
		System.Int32 local91 = singletonEntity.Index
		singletonEntity += local91
		System.Int64 local92 = singletonEntity * 0x5A0
		local90 -= local92
		 += local90
		System.UInt64 local95 = (System.UInt64) local90 / 60
		local95 += local95
		 += syncedEntityOrNull
		System.UInt64 local96 = (System.UInt64) syncedEntityOrNull / 60
		local96 += local96
		System.Int64 local97 = local96 * 60
		syncedEntityOrNull -= local97

		System.String string = local95.ToString()

		System.String string2 = local95.ToString()

		System.String string3 = System.String.Concat(string, "h ", string2, "m") //(String str0, String str1, String str2, String str3)

		if (singletonEntity != 0)
            goto INSN_1829A897C
        endif
		  = string.
		System.Int64 local103 = 1
		  = string.
		StunLocalization.LocalizedKeyValue[] local104 = new StunLocalization.LocalizedKeyValue[1]

		StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		local104[0] = constant117
		local104[0] = local108
		local104[0] = local109
		local104[0] = local110

		singletonEntity.Set()
		System.Int64 local113 = 1

		INSN_1829A897C:
		ulong local114 = 0

		INSN_1829A897F:
		  = singletonEntity.

		StunShared.UI.Evaluateable/State state = singletonEntity.Evaluate(local113) //(Boolean show)
		ulong local117 = 0
		ProjectM.UI.UIDataSystem _UIDataSystem3 = this._UIDataSystem

		if ( == local117)
            goto INSN_1829A8A9B
        endif

		T value = singletonEntity.Value
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		System.Single timeSinceDayStart = singletonEntity.TimeSinceDayStart

		System.Boolean isBloodMoonDay = singletonEntity.IsBloodMoonDay()

		INSN_1829A8A9B:
		StunLocalization.LocalizedKeyValue local125 = local104[14]
		StunLocalization.LocalizedKeyValue local127 = local104[14]
		ulong local128 = 0
		ulong local129 = 0
		StunLocalization.LocalizedKeyValue local130 = local104[14]

		if (local129 >= local130.FloatValue)
            goto INSN_1829A8E3A
        endif
		StunLocalization.LocalizedKeyValue local131 = local104[14]
		System.Int32 0 = 0
		ulong local132 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		System.String format = local131.IntValue.Format

		if (local128 >= local114)
            goto INSN_1829A8D14
        endif
		  = format.

		INSN_1829A8BC1:
		System.Int64 local134 = 1
		  = format.
		  = format.
		StunLocalization.LocalizedKeyValue[] local135 = new StunLocalization.LocalizedKeyValue[1]

		System.String timeString = StunShared.UI.UIHelper.GetTimeString(0x3F800000) //(Single timeLeft)

		StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create()
		local135[0] = constant147
		local135[0] = local141
		local135[0] = local142
		local135[0] = local143

		local128.Set()
		System.Int64 local146 = 1

		INSN_1829A8C75:
		System.Int64 local147 = 1
		  = localizedKeyValue2.
		  = localizedKeyValue2.
		StunLocalization.LocalizedKeyValue[] local148 = new StunLocalization.LocalizedKeyValue[1]

		System.String timeString2 = StunShared.UI.UIHelper.GetTimeString(0x3F800000) //(Single timeLeft)

		StunLocalization.LocalizedKeyValue localizedKeyValue3 = StunLocalization.LocalizedKeyValue.Create()
		local148[0] = constant155
		local148[0] = local154
		System.String format2 = localizedKeyValue3.FloatValue.Format
		local148[0] = format2
		local148[0] = local156

		INSN_1829A8D14:

		if (local146 == 0)
            goto INSN_1829A8D28
        endif
		  = localizedKeyValue3.

		INSN_1829A8D28:
		  = localizedKeyValue3.

		.SetColor()
		  = localizedKeyValue3.
		  = local129.
		  = localizedKeyValue3.

		if (local128 >= local114)
            goto INSN_1829A8DEA
        endif
		  = localizedKeyValue3.

		INSN_1829A8DEA:

		if (local146 == 0)
            goto INSN_1829A8E01
        endif
		  = localizedKeyValue3.

		INSN_1829A8E01:
		  = localizedKeyValue3.

		localizedKeyValue3.SetFontMaterial(local129) //(Material material)
		local128 += 1

		INSN_1829A8E3A:
		StunLocalization.LocalizedKeyValue local160 = local148[2]

		if (local146 == 0)
            goto INSN_1829A8E49
        endif
		StunLocalization.LocalizedKeyValue local161 = local148[5]

		INSN_1829A8E49:
		StunLocalization.LocalizedKeyValue local162 = local148[3]

		[instruction error - managed method being called is null]
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		StunLocalization.FloatValue floatValue = local160.FloatValue
		floatValue += floatValue
		System.Single local165 =  * 360

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Euler(0x3F800000, local29, local29) //(Single x, Single y, Single z)

		local148.set_localRotation()
		  = quaternion.

		if (0x3F800000 >= timeSinceDayStart)
            goto INSN_1829A9053
        endif

		if (local29 > timeSinceDayStart)
            goto INSN_1829A9021
        endif

		if (timeSinceDayStart > 0x3F800000)
            goto INSN_1829A8FEF
        endif
		  = quaternion.
		System.Int64 local170 = 1

		local148.Evaluate(0x3F800000, local170) //(Single t, Boolean invokeEventCallbacks)

		INSN_1829A8F8B:
		return

		INSN_1829A8FEF:
		  = quaternion.
		System.Single local171 =  * 0.5

		INSN_1829A9021:
		  = quaternion.
		System.Single local172 = local171 * 0.5

		INSN_1829A9053:

		if (local29 > 0x3F800000)
            goto INSN_1829A90AC
        endif

		if (0x3F800000 > constant199)
            goto INSN_1829A9083
        endif
		  = quaternion.

		INSN_1829A9083:
		  = quaternion.
		System.Single local173 =  * 0.5

		INSN_1829A90AC:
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



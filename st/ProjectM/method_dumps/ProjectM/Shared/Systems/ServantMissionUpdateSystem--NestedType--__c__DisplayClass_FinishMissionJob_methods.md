Type: <>c__DisplayClass_FinishMissionJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionUpdateSystem/ProjectM.Shared.Systems.<>c__DisplayClass_FinishMissionJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.ActiveServantMission>& activeServantMissionBuffer)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local7 = 0
		ulong local9 = 0

		System.Int32 length = .Length

		if (local9 < length)

		    T item = .Item
		      = .
		      = .
		      = .

		    if (local9 <= length)
		        ProjectM.Shared.Systems.ServantMissionUpdateSystem <>4__this = this.<>4__this
		        Unity.Collections.NativeList`1<Unity.Entities.Entity> _ServantList = <>4__this._ServantList

		        ProjectM.ServantHelper/ActiveMissionExtensions.GetValidServants()
		        ProjectM.Shared.Systems.ServantMissionUpdateSystem <>4__this2 = this.<>4__this

		        Unity.Entities.EntityManager entityManager = <>4__this2.EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.ServantMissionSetting> buffer = .GetBuffer<ProjectM.ServantMissionSetting>()

		        System.Boolean boolean = ProjectM.ServantHelper.TryGetMissionSetting()

		        if (boolean != False)
		            ProjectM.Shared.Systems.ServantMissionUpdateSystem <>4__this3 = this.<>4__this

		            Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		            System.Boolean boolean2 = .MoveNext()

		            if (boolean2 != False)

		                Unity.Entities.Entity current = .Current
		                ulong local30 = 0

		                [instruction error - managed method being called is null]

		                System.Boolean boolean3 = Unity.Entities.Entity.op_Equality(current, current) //(Entity lhs, Entity rhs)

		                if (boolean3 == False)
		                    ProjectM.Shared.Systems.ServantMissionUpdateSystem <>4__this4 = this.<>4__this

		                    Unity.Entities.EntityManager entityManager2 = <>4__this4.EntityManager

		                    System.Boolean boolean4 = .HasComponent<ProjectM.ServantPower>(current) //(Entity entity)

		                    if (boolean4 != False)
		                        ProjectM.Shared.Systems.ServantMissionUpdateSystem <>4__this5 = this.<>4__this

		                        Unity.Entities.EntityManager entityManager3 = <>4__this5.EntityManager
		                        Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMapping = this.prefabMapping
		                        ProjectM.Shared.Systems.ServantMissionUpdateSystem <>4__this6 = this.<>4__this

		                        Unity.Entities.Entity[] entityArray = .ToArray()

		                        System.Single missionSuccessChanceForServant = ProjectM.ServantHelper.GetMissionSuccessChanceForServant()
		                        Unity.Mathematics.Random randomHelper = this.randomHelper
		                        System.UInt32 local49 = randomHelper.state
		                        this.randomHelper = local49
		                        ProjectM.Shared.Systems.ServantMissionUpdateSystem <>4__this7 = this.<>4__this

		                        Unity.Entities.EntityManager entityManager4 = <>4__this7.EntityManager

		                        ProjectM.ServantConnectedCoffin componentData = .GetComponentData<ProjectM.ServantConnectedCoffin>()
		                          = componentData.
		                        ProjectM.Shared.Systems.ServantMissionUpdateSystem <>4__this8 = this.<>4__this

		                        Unity.Entities.EntityManager entityManager5 = <>4__this8.EntityManager

		                        ProjectM.ServantCoffinstation componentData2 = .GetComponentData<ProjectM.ServantCoffinstation>()
		                        System.Single convertionProgress = componentData2.ConvertionProgress
		                          = componentData2.
		                        System.Byte byte0010 = componentData2.ServantName.bytes.offset0016.byte0010
		                        System.Byte byte00102 = componentData2.ServantName.bytes.offset0032.byte0010
		                        System.Byte byte0058 = componentData2.ServantName.bytes.byte0058
		                        System.Double recuperateEndTime = componentData2.RecuperateEndTime

		                        if ( != 0)
                                    goto INSN_18473D7E2
                                endif
		                        EntityCommandBufferSafe postUpdateCommandBuffer = this.postUpdateCommandBuffer

		                        ProjectM.Shared.DestroyUtility.Destroy()

		                        INSN_18473D7E2:

		                        .Add()
		                        ProjectM.Shared.Systems.ServantMissionUpdateSystem <>4__this9 = this.<>4__this

		                        Unity.Entities.EntityManager entityManager6 = <>4__this9.EntityManager
		                        ProjectM.Shared.Systems.ServantMissionUpdateSystem <>4__this10 = this.<>4__this
		                        ProjectM.GameDataSystem _GameDataSystem = <>4__this10._GameDataSystem
		                        Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMapping2 = this.prefabMapping
		                        Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> ItemHashLookupMap = _GameDataSystem.<ItemHashLookupMap>k__BackingField

		                        ProjectM.ServantHelper.AddRandomizedLootFromMission()

		                        if (this.buildCostsDisabled == False)
                                    goto INSN_18473D904
                                endif

		                        INSN_18473D904:
		                        Unity.Mathematics.Random randomHelper2 = this.randomHelper
		                        System.UInt32 local83 = randomHelper2.state
		                        this.randomHelper = local83
		                        ulong local84 = 0

		                        if (local84 == 0)
                                    goto INSN_18473DAF5
                                endif
		                        ProjectM.Shared.Systems.ServantMissionUpdateSystem <>4__this11 = this.<>4__this

		                        Unity.Entities.EntityManager entityManager7 = <>4__this11.EntityManager

		                        Unity.Entities.DynamicBuffer`1<ProjectM.ServantInjuredChance> buffer2 = .GetBuffer<ProjectM.ServantInjuredChance>()
		                        ulong local92 = 0

		                        System.Int32 length2 = .Length

		                        if (local92 >= length2)
                                    goto INSN_18473D9F6
                                endif

		                        T item2 = .Item
		                          = .
		                        local92 += 1

		                        INSN_18473D9F6:
		                        Unity.Mathematics.Random randomHelper3 = this.randomHelper
		                        System.UInt32 local96 = randomHelper3.state
		                        this.randomHelper = local96

		                        System.Int32 int32 = UnityEngine.Mathf.RoundToInt()
		                        ulong local99 = 0
		                        ulong local100 = 0
		                        ulong local101 = 0

		                        System.Int32 length3 = .Length

		                        if (local101 >= length3)
                                    goto INSN_18473DAC3
                                endif

		                        T item3 = .Item
		                          = .

		                        if (local99 >= randomHelper3)
                                    goto INSN_18473DAB3
                                endif
		                        local101 += 1

		                        INSN_18473DAB3:

		                        INSN_18473DAC3:

		                        INSN_18473DAF5:
		                        ProjectM.Shared.Systems.ServantMissionUpdateSystem <>4__this12 = this.<>4__this

		                        Unity.Entities.EntityManager entityManager8 = <>4__this12.EntityManager

		                        .SetComponentData<ProjectM.ServantCoffinstation>()

		                        ..ctor()
		                        ProjectM.Shared.Systems.ServantMissionUpdateSystem <>4__this13 = this.<>4__this

		                        Unity.Entities.EntityManager entityManager9 = <>4__this13.EntityManager

		                        ProjectM.Team componentData3 = .GetComponentData<ProjectM.Team>()
		                          = componentData3.

		                        .GetAlliedUsers()
		                        ulong local116 = 0

		                        System.Int32 length4 = .Length

		                        if (local116 >= length4)
                                    goto INSN_18473DD88
                                endif
		                        ProjectM.Shared.Systems.ServantMissionUpdateSystem <>4__this14 = this.<>4__this

		                        Unity.Entities.EntityManager entityManager10 = <>4__this14.EntityManager

		                        ProjectM.Network.NetworkId componentData4 = .GetComponentData<ProjectM.Network.NetworkId>()
		                        EntityCommandBufferSafe postUpdateCommandBuffer2 = this.postUpdateCommandBuffer
		                        ProjectM.Shared.Systems.ServantMissionUpdateSystem <>4__this15 = this.<>4__this

		                        Unity.Entities.EntityManager entityManager11 = <>4__this15.EntityManager

		                        Unity.Entities.Entity item4 = .Item

		                        ProjectM.Network.User componentData5 = .GetComponentData<ProjectM.Network.User>()
		                        ProjectM.NetworkedEntity localCharacter = componentData5.LocalCharacter
		                        System.UInt64 platformId = componentData5.PlatformId
		                          = componentData5.
		                        System.Byte byte0002 = componentData5.CharacterName.bytes.offset0016.byte0002
		                        System.Byte byte00022 = componentData5.CharacterName.bytes.offset0032.byte0002
		                        System.Byte byte0050 = componentData5.CharacterName.bytes.byte0050
		                          = componentData5.

		                        Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.ServantMissionFinishedEvent>()
		                        local116 += 1

		                        INSN_18473DD88:
		                        local7 += 1

		                        .Dispose()

		                        if (local6 != 0)
                                    goto INSN_18473DF3C
                                endif

		                        if (local7 != 0)
		                            System.Int32 -1 = 4294967295

		                            if ( == 931)
		                            endif
                                    
		                            local7 += 1

		                            .Dispose()

		                            if (local6 != 0)
                                        goto INSN_18473DF74
                                    endif

		                            if (local7 == 0)
                                        goto INSN_18473DEA3
                                    endif
		                            System.Int32 -1 = 4294967295

		                            if ( == 975)
                                        goto INSN_18473DEB1
                                    endif

		                            INSN_18473DEA3:
		                        endif
                                
		                        local9 += 1
		                    endif
                            

		                    if (local8 == 0xFFFFFFFFFFFFFFFF)
                                goto INSN_18473DED1
                            endif

		                    .RemoveAt(local8) //(Int32 index)

		                    INSN_18473DED1:
		                    return
		                    throw new System.NullReferenceException()
		                    throw new System.NullReferenceException()
		                    throw new System.NullReferenceException()
		                    throw new System.NullReferenceException()

		                    INSN_18473DF3C:
		                    throw new System.NullReferenceException()
		                    throw new System.NullReferenceException()
		                    throw new System.NullReferenceException()
		                    throw new System.NullReferenceException()
		                    throw new System.NullReferenceException()
		                    throw new System.NullReferenceException()
		                    throw new System.NullReferenceException()
		                    throw new System.NullReferenceException()
		                    throw new System.NullReferenceException()

		                    INSN_18473DF74:



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionUpdateSystem/ProjectM.Shared.Systems.<>c__DisplayClass_FinishMissionJob
	System.Void ReadFromDisplayClass(ProjectM.Shared.Systems.ServantMissionUpdateSystem/<>c__DisplayClass11_0& displayClass)
		  = displayClass.
		  = displayClass.
		  = displayClass.
		this.missionSettings = constant1
		this. = 
		this. = 
		this. = 
		ProjectM.ServerTime serverTime = displayClass.serverTime
		this.serverTime = serverTime
		ProjectM.Shared.Systems.ServantMissionUpdateSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		Unity.Entities.Entity servantMissionSettingsEntity = displayClass.servantMissionSettingsEntity
		this.servantMissionSettingsEntity = servantMissionSettingsEntity
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMapping = displayClass.prefabMapping
		this.prefabMapping = prefabMapping
		Unity.Mathematics.Random randomHelper = displayClass.randomHelper
		this.randomHelper = randomHelper
		Unity.Collections.NativeList`1<Unity.Entities.Entity> servantsToDebuff = displayClass.servantsToDebuff
		this.servantsToDebuff = servantsToDebuff
		ProjectM.GameDataSystem gameDataSystem = displayClass.gameDataSystem
		this.gameDataSystem = gameDataSystem
		System.Boolean buildCostsDisabled = displayClass.buildCostsDisabled
		this.buildCostsDisabled = buildCostsDisabled
		EntityCommandBufferSafe postUpdateCommandBuffer = displayClass.postUpdateCommandBuffer
		this.postUpdateCommandBuffer = postUpdateCommandBuffer
		ProjectM.TeamCheckerMain teamChecker = displayClass.teamChecker
		this.teamChecker = teamChecker
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = displayClass.teamChecker._TeamsChecked
		this.teamChecker._TeamsChecked = _TeamsChecked
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionUpdateSystem/ProjectM.Shared.Systems.<>c__DisplayClass_FinishMissionJob
	System.Void WriteToDisplayClass(ProjectM.Shared.Systems.ServantMissionUpdateSystem/<>c__DisplayClass11_0& displayClass)
		  = this.
		  = this.
		  = this.
		displayClass.missionSettings = constant1
		displayClass. = 
		displayClass. = 
		displayClass. = 
		ProjectM.ServerTime serverTime = this.serverTime
		displayClass.serverTime = serverTime
		ProjectM.Shared.Systems.ServantMissionUpdateSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		Unity.Entities.Entity servantMissionSettingsEntity = this.servantMissionSettingsEntity
		displayClass.servantMissionSettingsEntity = servantMissionSettingsEntity
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMapping = this.prefabMapping
		displayClass.prefabMapping = prefabMapping
		Unity.Mathematics.Random randomHelper = this.randomHelper
		displayClass.randomHelper = randomHelper
		Unity.Collections.NativeList`1<Unity.Entities.Entity> servantsToDebuff = this.servantsToDebuff
		displayClass.servantsToDebuff = servantsToDebuff
		ProjectM.GameDataSystem gameDataSystem = this.gameDataSystem
		displayClass.gameDataSystem = gameDataSystem
		System.Boolean buildCostsDisabled = this.buildCostsDisabled
		displayClass.buildCostsDisabled = buildCostsDisabled
		EntityCommandBufferSafe postUpdateCommandBuffer = this.postUpdateCommandBuffer
		displayClass.postUpdateCommandBuffer = postUpdateCommandBuffer
		ProjectM.TeamCheckerMain teamChecker = this.teamChecker
		displayClass.teamChecker = teamChecker
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = this.teamChecker._TeamsChecked
		displayClass.teamChecker._TeamsChecked = _TeamsChecked
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionUpdateSystem/ProjectM.Shared.Systems.<>c__DisplayClass_FinishMissionJob
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Shared.Systems.ServantMissionUpdateSystem/ProjectM.Shared.Systems.<>c__DisplayClass_FinishMissionJob._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionUpdateSystem/ProjectM.Shared.Systems.<>c__DisplayClass_FinishMissionJob
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)

		if (constant1 == 0)
		endif
        
		ulong local3 = 0

		ProjectM.Shared.Systems.ServantMissionUpdateSystem/ProjectM.Shared.Systems.<>c__DisplayClass_FinishMissionJob/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Shared.Systems.ServantMissionUpdateSystem/ProjectM.Shared.Systems.<>c__DisplayClass_FinishMissionJob/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		ProjectM.Shared.Systems.ServantMissionUpdateSystem/ProjectM.Shared.Systems.<>c__DisplayClass_FinishMissionJob <>c__DisplayClass_FinishMissionJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Shared.Systems.ServantMissionUpdateSystem/ProjectM.Shared.Systems.<>c__DisplayClass_FinishMissionJob>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_FinishMissionJob.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionUpdateSystem/ProjectM.Shared.Systems.<>c__DisplayClass_FinishMissionJob
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 80 = 80
		ulong local4 = 0

		ProjectM.Shared.Systems.ServantMissionUpdateSystem/ProjectM.Shared.Systems.<>c__DisplayClass_FinishMissionJob/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.Shared.Systems.ServantMissionUpdateSystem/ProjectM.Shared.Systems.<>c__DisplayClass_FinishMissionJob._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionUpdateSystem/ProjectM.Shared.Systems.<>c__DisplayClass_FinishMissionJob
	System.Void ScheduleTimeInitialize(ProjectM.Shared.Systems.ServantMissionUpdateSystem componentSystem, ProjectM.Shared.Systems.ServantMissionUpdateSystem/<>c__DisplayClass11_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass11_0& displayClass)
		return



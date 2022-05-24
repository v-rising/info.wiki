Type: HandleCreateCharacterEventSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.HandleCreateCharacterEventSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.ServerBootstrapSystem existingSystem2 = world2.GetExistingSystem<ProjectM.ServerBootstrapSystem>()
		this._BootstrapSystem = existingSystem2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.CreateCharacterEvent>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local7[1] = componentType2

		[instruction error - managed method being called is null]
		this._CreateCharacterEventQuery = constant23

		base.RequireForUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HandleCreateCharacterEventSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Int32 80 = 80
		ulong local6 = 0
		ProjectM.ServerBootstrapSystem _BootstrapSystem = this._BootstrapSystem
		ProjectM.GameBootstrap _GameBootstrap = _BootstrapSystem._GameBootstrap
		ulong local10 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_GameBootstrap, local10) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap

		    Unity.Entities.Entity characterCustomizationSettings = _PrefabCollectionSystem.CharacterCustomizationSettings

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.CharacterCustomizationSettingsComponent componentData = .GetComponentData<ProjectM.CharacterCustomizationSettingsComponent>()

		    Unity.Collections.NativeArray`1<ProjectM.Network.CreateCharacterEvent> nativeArray = .ToComponentDataArray<ProjectM.Network.CreateCharacterEvent>()

		    Unity.Collections.NativeArray`1<ProjectM.Network.FromCharacter> nativeArray2 = .ToComponentDataArray<ProjectM.Network.FromCharacter>()

		    if (local2 < )
		        local2 += local2

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        ProjectM.Network.User componentData2 = .GetComponentData<ProjectM.Network.User>()
		        ProjectM.NetworkedEntity localCharacter = componentData2.LocalCharacter
		        System.UInt64 platformId = componentData2.PlatformId
		          = componentData2.
		        System.Byte byte0002 = componentData2.CharacterName.bytes.offset0016.byte0002
		        System.Byte byte00022 = componentData2.CharacterName.bytes.offset0032.byte0002
		        System.Byte byte0050 = componentData2.CharacterName.bytes.byte0050
		          = componentData2.

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        System.Boolean boolean2 = .Exists()

		        if (boolean2 == False)

		            Unity.Entities.EntityManager entityManager4 = base.EntityManager

		            System.Boolean boolean3 = .Exists()

		            if (boolean3 == False)
		                System.Int32 0 = 0
		                 += 0

		                System.String string = .ToString()

		                System.Boolean boolean4 = this.TryIsNameValid()

		                if (boolean4 != False)

		                    base.SetComponent<ProjectM.Network.User>()

		                    if ( <= 0)

		                        UnityEngine.Debug.LogError("USER HAS NO NAME!") //(Object message)
		                    endif
                            
		                    ulong local51 = 0
		                    System.Int32 1 = 1

		                    System.Int32 int32 = UnityEngine.Mathf.Clamp(byte0050, local51, 1) //(Int32 value, Int32 min, Int32 max)

		                    if (int32 != 0)
                                goto INSN_181F9FE32
                            endif

		                    Unity.Entities.EntityManager entityManager5 = base.EntityManager

		                    Unity.Entities.DynamicBuffer`1<ProjectM.MaleFacesEntry> buffer = .GetBuffer<ProjectM.MaleFacesEntry>()

		                    Unity.Entities.EntityManager entityManager6 = base.EntityManager

		                    Unity.Entities.DynamicBuffer`1<ProjectM.MaleHairsEntry> buffer2 = .GetBuffer<ProjectM.MaleHairsEntry>()

		                    Unity.Entities.EntityManager entityManager7 = base.EntityManager

		                    Unity.Entities.DynamicBuffer`1<ProjectM.MaleFeaturesEntry> buffer3 = .GetBuffer<ProjectM.MaleFeaturesEntry>()

		                    Unity.Entities.EntityManager entityManager8 = base.EntityManager

		                    Unity.Entities.DynamicBuffer`1<ProjectM.MaleAccessoriesEntry> buffer4 = .GetBuffer<ProjectM.MaleAccessoriesEntry>()

		                    System.Byte byte = this.CheckFeaturesRequirements<ProjectM.MaleFacesEntry>()

		                    System.Byte byte2 = this.CheckFeaturesRequirements<ProjectM.MaleHairsEntry>()

		                    System.Byte byte3 = this.CheckFeaturesRequirements<ProjectM.MaleFeaturesEntry>()

		                    System.Byte byte4 = this.CheckFeaturesRequirements<ProjectM.MaleAccessoriesEntry>()

		                    INSN_181F9FE32:

		                    if (byte4 != constant111)
                                goto INSN_181FA0491
                            endif

		                    Unity.Entities.EntityManager entityManager9 = base.EntityManager

		                    Unity.Entities.DynamicBuffer`1<ProjectM.FemaleFacesEntry> buffer5 = .GetBuffer<ProjectM.FemaleFacesEntry>()

		                    Unity.Entities.EntityManager entityManager10 = base.EntityManager

		                    Unity.Entities.DynamicBuffer`1<ProjectM.FemaleHairsEntry> buffer6 = .GetBuffer<ProjectM.FemaleHairsEntry>()

		                    Unity.Entities.EntityManager entityManager11 = base.EntityManager

		                    Unity.Entities.DynamicBuffer`1<ProjectM.FemaleFeaturesEntry> buffer7 = .GetBuffer<ProjectM.FemaleFeaturesEntry>()

		                    Unity.Entities.EntityManager entityManager12 = base.EntityManager

		                    Unity.Entities.DynamicBuffer`1<ProjectM.FemaleAccessoriesEntry> buffer8 = .GetBuffer<ProjectM.FemaleAccessoriesEntry>()

		                    System.Byte byte5 = this.CheckFeaturesRequirements<ProjectM.FemaleFacesEntry>()

		                    System.Byte byte6 = this.CheckFeaturesRequirements<ProjectM.FemaleHairsEntry>()

		                    System.Byte byte7 = this.CheckFeaturesRequirements<ProjectM.FemaleFeaturesEntry>()
		                    byte3 = byte7

		                    System.Byte byte8 = this.CheckFeaturesRequirements<ProjectM.FemaleAccessoriesEntry>()
		                    byte4 = byte8

		                    System.Byte byte9 = this.CheckAndClampFeature()

		                    System.Byte byte10 = this.CheckAndClampFeature()

		                    System.Byte byte11 = this.CheckAndClampFeature()

		                    Unity.Entities.EntityManager entityManager13 = base.EntityManager
		                    ulong local117 = 0

		                    Unity.Entities.Entity entity = this.CreateFadeToBlackEntity()

		                    Unity.Entities.EntityManager entityManager14 = base.EntityManager

		                    .SetComponentData<ProjectM.Network.User>()

		                    Unity.Entities.EntityManager entityManager15 = base.EntityManager

		                    Unity.Entities.Entity entity2 = .CreateEntity()

		                    Unity.Core.TimeData time = base.Time

		                    Unity.Entities.EntityManager entityManager16 = base.EntityManager

		                    System.Boolean boolean5 = .AddComponentData<ProjectM.CreateCharacterEventInternal>()
		                else

		                    Unity.Entities.EntityManager entityManager17 = base.EntityManager

		                    Unity.Entities.Entity entity3 = NetworkEvents.SendEvent<ProjectM.Network.CreateCharacterResponseEvent>()
		                else

		                    UnityEngine.Debug.LogWarning("CreateCharacterEvent Fade to black entity already existed! Did the user send two create character events on the same frame?") //(Object message)
		                else

		                    UnityEngine.Debug.LogWarning("CreateCharacterEvent invoked for a user that already had a character. Ignoring event!") //(Object message)
		                endif
                        
		                local2 += 1

		                System.String string2 = System.String.Format()

		                UnityEngine.Debug.Log(string2) //(Object message)
		                local2 += 1
		            endif
                    

		            Unity.Entities.EntityManager entityManager18 = base.EntityManager
		            Unity.Entities.EntityQuery _CreateCharacterEventQuery = this._CreateCharacterEventQuery

		            .DestroyEntity(_CreateCharacterEventQuery) //(EntityQuery entityQuery)
		            local2 += 1
		            throw new System.MissingMethodException()

		            if (local2 != 0)
                        goto INSN_181FA04DA
                    endif

		            if (local2 == 0)
                        goto INSN_181FA0438
                    endif
		            System.Int32 -1 = 4294967295

		            if ( != 0x46F)
                        goto INSN_181FA0438
                    endif

		            INSN_181FA0438:
		            throw new System.MissingMethodException()

		            if (local2 != 0)
                        goto INSN_181FA04E5
                    endif
		        endif
                
		        return

		        INSN_181FA0491:
		        System.NotImplementedException notImplementedException = new System.NotImplementedException()

		        notImplementedException..ctor("Unless we added a third gender, this won't happen due to clamping above") //(String message)

		        INSN_181FA04DA:

		        INSN_181FA04E5:



	Generated Pseudocode:

	Declaring Type: ProjectM.HandleCreateCharacterEventSystem
	System.Boolean TryIsNameValid(Unity.Entities.Entity userEntity, System.String characterNameString, ProjectM.CreateCharacterFailureReason& invalidReason)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 2 = 2

		Project.Shared.ValidNameResult validNameResult = Project.Shared.ValidNameChecker.GetValidNameResult(characterNameString, 2) //(String name, ValidNameMode nameMode)

		if (validNameResult == 1)

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		    ulong local10 = 0

		    .ScheduleTimeInitialize(this, local5) //(HandleCreateCharacterEventSystem componentSystem, <>c__DisplayClass5_0& displayClass)

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>TryIsNameValid_LambdaJob0_entityQuery = this.<>TryIsNameValid_LambdaJob0_entityQuery
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.HandleCreateCharacterEventSystem/ProjectM.<>c__DisplayClass_TryIsNameValid_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>TryIsNameValid_LambdaJob0_profilerMarker = this.<>TryIsNameValid_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.HandleCreateCharacterEventSystem/ProjectM.<>c__DisplayClass_TryIsNameValid_LambdaJob0>(local10, <>TryIsNameValid_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local10) //(IntPtr markerPtr)

		    if (constant22 != 0)
                goto INSN_181FA06F8
            endif

		    .WriteToDisplayClass(local5) //(<>c__DisplayClass5_0& displayClass)

		    if ( == 0)
		    else
		    else
		    endif
            
		    ulong local19 = 0
		endif
        
		return local19

		INSN_181FA06F8:



	Generated Pseudocode:

	Declaring Type: ProjectM.HandleCreateCharacterEventSystem
	System.Byte CheckFeaturesRequirements(System.Byte index, ProjectM.Shared.UserContentFlags userContent, Unity.Entities.DynamicBuffer`1<T> features, System.Byte defaultIndex)
		System.Int32 local5 = userContent.value__

		System.Int32 length = features.Length
		ulong local8 = 0
		System.Int32 local9 = length - 1

		System.Int32 int32 = UnityEngine.Mathf.Clamp(index, local8, local9) //(Int32 value, Int32 min, Int32 max)
		  = index.

		[instruction error - managed method being called is null]

		if (int32 != null)

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle()

		    System.String string = System.String.Format("{0} of type {1} - Failure - Selected index: {2}", "CheckFeaturesRequirements", typeFromHandle, typeFromHandle) //(String format, Object arg0, Object arg1, Object arg2)

		    UnityEngine.Debug.LogWarning(string) //(Object message)
		else
		endif
        
		return int32



	Generated Pseudocode:

	Declaring Type: ProjectM.HandleCreateCharacterEventSystem
	System.Byte CheckAndClampFeature(System.Byte index, System.Byte featureCount)

		if (featureCount == constant5)

		    UnityEngine.Debug.LogWarning("CheckAndClampFeature Failure - Zero features available!") //(Object message)
		endif
        
		ulong local5 = 0

		System.Int32 int32 = UnityEngine.Mathf.Clamp(index, local5, featureCount) //(Int32 value, Int32 min, Int32 max)
		return int32



	Generated Pseudocode:

	Declaring Type: ProjectM.HandleCreateCharacterEventSystem
	Unity.Entities.Entity CreateFadeToBlackEntity(Unity.Entities.EntityManager entityManager, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap, ProjectM.Network.FromCharacter fromCharacter)
		ProjectM.ServerBootstrapSystem _BootstrapSystem = this._BootstrapSystem
		ProjectM.ServerHostData _ServerHostData = _BootstrapSystem._ServerHostData
		ProjectM.PrefabGUID fadeToBlackPrefabGuid = _ServerHostData.FadeToBlackPrefabGuid

		Unity.Entities.Entity item = prefabLookupMap.Item

		Unity.Entities.Entity entity = .Instantiate(item) //(Entity srcEntity)

		.SetComponentData<ProjectM.EntityOwner>()

		System.Boolean boolean = base.HasComponent<ProjectM.FadeToBlack_Manual>(item) //(Entity entity)

		if (boolean != False)

		    ProjectM.FadeToBlack_Manual component = .GetComponent<ProjectM.FadeToBlack_Manual>()

		    .SetComponentData<ProjectM.FadeToBlack_Manual>()
		endif
        
		return entity
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HandleCreateCharacterEventSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HandleCreateCharacterEventSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local5[0] = componentType
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		this.<>TryIsNameValid_LambdaJob0_entityQuery = constant28
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local10 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local10, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.HandleCreateCharacterEventSystem/ProjectM.<>c__DisplayClass_TryIsNameValid_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local11 = 0
		ulong local12 = 0
		System.Int32 constant34 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("TryIsNameValid_LambdaJob0", {'constant34' (constant value of type System.UInt16)}, local11, local12) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>TryIsNameValid_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HandleCreateCharacterEventSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForTryIsNameValid_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



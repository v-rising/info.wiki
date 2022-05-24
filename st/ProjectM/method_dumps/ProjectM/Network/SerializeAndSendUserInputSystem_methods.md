Type: SerializeAndSendUserInputSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SerializeAndSendUserInputSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.ClientNetworkState>()
		local1[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.OutgoingNetBuffer>()
		local1[1] = componentType2

		[instruction error - managed method being called is null]
		this._SerializeQuery = constant20

		Unity.Entities.World world = base.World

		ProjectM.ClientBootstrapSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.ClientBootstrapSystem>()
		this._ClientBootstrapSystem = orCreateSystem

		base.RequireSingletonForUpdate<ProjectM.Network.ClientNetworkState>()
		ulong local8 = 0
		ulong local9 = 0
		System.Int32 1 = 1
		System.Int32 4 = 4

		..ctor(local9, 4, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		this._EmptyInputCommands = local8

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._WorldFrame = constant31

		Unity.Entities.World world2 = base.World

		ProjectM.Tiles.TileModelSpatialLookupMap existingSystem = world2.GetExistingSystem<ProjectM.Tiles.TileModelSpatialLookupMap>()
		this._TileModelSpatialLookupMap = existingSystem
		ulong local17 = 0

		..ctor(4, 4) //(Int32 initialCapacity, Allocator allocator)
		this._CachedTeamsChecked = local17

		Unity.Entities.World world3 = base.World
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _CachedTeamsChecked = this._CachedTeamsChecked

		ProjectM.TeamCheckerMain teamCheckerMain = ProjectM.TeamCheckerMain.Create()
		this._TeamChecker = constant41
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = teamCheckerMain._TeamsChecked
		this._TeamChecker._TeamsChecked = _TeamsChecked
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SerializeAndSendUserInputSystem
	System.Void OnDestroy()
		throw new System.MissingMethodException()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SerializeAndSendUserInputSystem
	System.Void OnUpdate()
		ulong local1 = 0

		System.Boolean boolean = base.HasSingleton<ProjectM.Replays.ClientReplayPlayerEnabled>()

		if (boolean == False)
		    ProjectM.ClientBootstrapSystem _ClientBootstrapSystem = this._ClientBootstrapSystem

		    if (_ClientBootstrapSystem._HasBeenConnected != False)

		        base.CompleteDependency()

		        System.Boolean boolean2 = base.HasSingleton<ProjectM.Network.LocalUser>()

		        if (boolean2 != False)
                    goto INSN_1847F62B3
                endif
		        Unity.Collections.NativeArray`1<ProjectM.Network.InputCommandBufferElement> _EmptyInputCommands = this._EmptyInputCommands

		        System.Boolean isInSafeSpace = this.IsInSafeSpace()
		        boolean2 = isInSafeSpace

		        ProjectM.WorldFrame singleton = .GetSingleton()
		        System.Int32 local15 = singleton.Frame

		        Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.ClientNetworkState> componentTypeHandle = .GetComponentTypeHandle<ProjectM.Network.ClientNetworkState>()

		        Unity.Entities.BufferTypeHandle`1<ProjectM.Network.ReceivedServerFrame> bufferTypeHandle = .GetBufferTypeHandle<ProjectM.Network.ReceivedServerFrame>()

		        Unity.Entities.BufferTypeHandle`1<ProjectM.Network.OutgoingNetBuffer> bufferTypeHandle2 = .GetBufferTypeHandle<ProjectM.Network.OutgoingNetBuffer>()
		          = bufferTypeHandle2.
		          = bufferTypeHandle2.
		          = bufferTypeHandle2.
		          = bufferTypeHandle2.
		          = bufferTypeHandle2.
		          = bufferTypeHandle2.
		          = bufferTypeHandle2.
		          = bufferTypeHandle2.
		          = bufferTypeHandle2.
		          = bufferTypeHandle2.
		          = bufferTypeHandle2.
		          = bufferTypeHandle2.
		        System.Int64 local21 = 2
		        Unity.Entities.EntityQuery _SerializeQuery = this._SerializeQuery
		          = bufferTypeHandle2.
		        this._CachedTeamsChecked.m_DeprecatedAllocator = constant46
		          = bufferTypeHandle2.
		        this._CachedTeamsChecked.m_DeprecatedAllocator = 
		          = bufferTypeHandle2.
		        this._CachedTeamsChecked.m_DeprecatedAllocator = constant46
		          = bufferTypeHandle2.
		        this._CachedTeamsChecked.m_DeprecatedAllocator = 
		          = bufferTypeHandle2.
		        this._CachedTeamsChecked.m_DeprecatedAllocator = constant46
		          = bufferTypeHandle2.
		        this._CachedTeamsChecked.m_DeprecatedAllocator = 
		          = bufferTypeHandle2.
		        this._CachedTeamsChecked.m_DeprecatedAllocator = constant46
		        this._CachedTeamsChecked.m_DeprecatedAllocator = 

		        if (boolean2 == False)
		              = bufferTypeHandle2.
		              = bufferTypeHandle2.
		            this._CachedTeamsChecked.m_DeprecatedAllocator = constant47
		              = bufferTypeHandle2.
		            this._CachedTeamsChecked.m_DeprecatedAllocator = 
		              = bufferTypeHandle2.
		            this._CachedTeamsChecked.m_DeprecatedAllocator = constant47
		            this._CachedTeamsChecked.m_DeprecatedAllocator = 
		            this._CachedTeamsChecked.m_DeprecatedAllocator = local21

		            Unity.Entities.JobChunkExtensions.Run<ProjectM.Network.SerializeAndSendUserInputSystem/SerializeUserInputJob>()

		            ProjectM.Network.ClientNetworkState singleton2 = .GetSingleton<ProjectM.Network.ClientNetworkState>()

		            if (singleton2 == 0)
                        goto INSN_1847F62A1
                    endif

		            Unity.Entities.Entity singletonEntity = .GetSingletonEntity()
		            ulong local27 = 0

		            Unity.Entities.EntityManager entityManager = base.EntityManager

		            Unity.Entities.DynamicBuffer`1<ProjectM.Network.OutgoingNetBuffer> buffer = .GetBuffer<ProjectM.Network.OutgoingNetBuffer>(local27) //(Entity entity)
		            ProjectM.ClientBootstrapSystem _ClientBootstrapSystem2 = this._ClientBootstrapSystem

		            Unity.Entities.DynamicBuffer`1<System.Byte> dynamicBuffer = .Reinterpret<System.Byte>()

		            Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		            System.Boolean boolean3 = _ClientBootstrapSystem2.SendPacketToServer()

		            if (boolean3 != False)
                        goto INSN_1847F62A1
                    endif

		            UnityEngine.Debug.LogError("Failed to send input event packet to server.") //(Object message)
		        endif
                
		    endif
            
		    return

		    INSN_1847F62B3:

		    Unity.Entities.Entity singletonEntity2 = .GetSingletonEntity()
		    ulong local40 = 0

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.Network.InputCommandBufferElement> buffer2 = .GetBuffer<ProjectM.Network.InputCommandBufferElement>(local40) //(Entity entity)

		    Unity.Collections.NativeArray`1<T> nativeArray2 = .AsNativeArray()
		    ulong local44 = 0

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    ProjectM.Controller componentData = .GetComponentData<ProjectM.Controller>(local44) //(Entity entity)
		    System.Int32 version = componentData.PreviouslyControlled.Version

		    System.Boolean boolean4 = .TryGetSyncedEntity(local44) //(Entity& entity)

		    if (boolean4 != False)
		        ulong local52 = 0

		        Unity.Entities.EntityManager entityManager4 = base.EntityManager

		        System.Boolean boolean5 = this.HasComponent<ProjectM.AbilityBar_Client>(local52) //(Entity entity)

		        if (boolean5 == False)
                    goto INSN_1847F6457
                endif
		        ulong local55 = 0

		        Unity.Entities.EntityManager entityManager5 = base.EntityManager

		        ProjectM.AbilityBar_Client componentData2 = this.GetComponentData<ProjectM.AbilityBar_Client>(local55) //(Entity entity)
		        System.Int32 _Value = componentData2.SimulatedData.LimitAbilityPriority._Value
		        this._CachedTeamsChecked.m_DeprecatedAllocator = constant92
		        System.Double castStartTime = componentData2.SimulatedData.CastStartTime
		        this._CachedTeamsChecked.m_DeprecatedAllocator = _Value
		        ProjectM.InterruptTypes interruptTypes = componentData2.SimulatedData.InterruptTypes
		        this._CachedTeamsChecked.m_DeprecatedAllocator = castStartTime
		        System.Int32 castCompletedCounter = componentData2.SimulatedData.CastCompletedCounter
		        this._CachedTeamsChecked.m_DeprecatedAllocator = interruptTypes
		        Unity.Entities.Entity _Entity = componentData2.SimulatedData.CastGroup._Entity
		        this._CachedTeamsChecked.m_DeprecatedAllocator = castCompletedCounter
		        System.Int32 version2 = componentData2.SimulatedData.CastAbility._Entity.Version
		        this._CachedTeamsChecked.m_DeprecatedAllocator = _Entity
		        ProjectM.NetworkedEntity previousCastAbility = componentData2.SimulatedData.PreviousCastAbility
		        this._CachedTeamsChecked.m_DeprecatedAllocator = version2
		        System.Single _Value2 = componentData2.SimulatedData.CooldownModifier._Value
		        this._CachedTeamsChecked.m_DeprecatedAllocator = previousCastAbility
		        System.UInt16 _Identifier = componentData2.SimulatedData.TravelCooldownModifier._Identifier
		        this._CachedTeamsChecked.m_DeprecatedAllocator = _Value2
		        ProjectM.ModifiableFloat spellCooldownModifier = componentData2.SimulatedData.SpellCooldownModifier
		        this._CachedTeamsChecked.m_DeprecatedAllocator = _Identifier
		        ProjectM.SequenceState castSequence = componentData2.CastSequence
		        System.Int32 handledServerInterruptCounter = componentData2.HandledServerInterruptCounter
		        this._CachedTeamsChecked.m_DeprecatedAllocator = spellCooldownModifier
		        this._CachedTeamsChecked.m_DeprecatedAllocator = castSequence
		        this._CachedTeamsChecked.m_DeprecatedAllocator = handledServerInterruptCounter

		        INSN_1847F6457:
		        ulong local70 = 0

		        Unity.Entities.EntityManager entityManager6 = base.EntityManager

		        System.Boolean boolean6 = this.HasComponent<ProjectM.Interactor>(local70) //(Entity entity)

		        if (boolean6 != False)
		            ulong local73 = 0

		            Unity.Entities.EntityManager entityManager7 = base.EntityManager

		            ProjectM.Interactor componentData3 = this.GetComponentData<ProjectM.Interactor>(local73) //(Entity entity)
		              = componentData3.
		            System.Byte generation = componentData3.TargetNetworkId.Generation
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SerializeAndSendUserInputSystem
	System.Boolean IsInSafeSpace()
		ProjectM.Tiles.TileModelSpatialLookupMap _TileModelSpatialLookupMap = this._TileModelSpatialLookupMap

		ProjectM.Tiles.SpatialLookupParams lookupParamsAndComplete = .GetLookupParamsAndComplete(_TileModelSpatialLookupMap) //(ComponentSystemBase system)
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileBounds> boundsType = lookupParamsAndComplete.BoundsType
		Unity.Entities.LookupCache m_Cache = lookupParamsAndComplete.BoundsType.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.DestroyTag> destroyType = lookupParamsAndComplete.DestroyType
		Unity.Entities.LookupCache m_Cache2 = lookupParamsAndComplete.DestroyType.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleFloor>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.TilePosition>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity2.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.TileData>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity3.m_Cache
		ProjectM.TeamCheckerMain _TeamChecker = this._TeamChecker
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = this._TeamChecker._TeamsChecked

		Unity.Entities.EntityManager entityManager = base.EntityManager

		.Clear()

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>IsInSafeSpace_LambdaJob0_entityQuery = this.<>IsInSafeSpace_LambdaJob0_entityQuery
		ulong local38 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Network.SerializeAndSendUserInputSystem/ProjectM.Network.<>c__DisplayClass_IsInSafeSpace_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>IsInSafeSpace_LambdaJob0_profilerMarker = this.<>IsInSafeSpace_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Network.SerializeAndSendUserInputSystem/ProjectM.Network.<>c__DisplayClass_IsInSafeSpace_LambdaJob0>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant35 != 0)
            goto INSN_1847F585A
        endif

		.WriteToDisplayClass()
		return constant39
		throw new System.NullReferenceException()

		INSN_1847F585A:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SerializeAndSendUserInputSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SerializeAndSendUserInputSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.Network.SerializeAndSendUserInputSystem.<>GetEntityQuery_ForIsInSafeSpace_LambdaJob0_From()
		this.<>IsInSafeSpace_LambdaJob0_entityQuery = constant11
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Network.SerializeAndSendUserInputSystem/ProjectM.Network.<>c__DisplayClass_IsInSafeSpace_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Network.SerializeAndSendUserInputSystem/ProjectM.Network.<>c__DisplayClass_IsInSafeSpace_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Network.SerializeAndSendUserInputSystem/ProjectM.Network.<>c__DisplayClass_IsInSafeSpace_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant21 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("IsInSafeSpace_LambdaJob0", {'constant21' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>IsInSafeSpace_LambdaJob0_profilerMarker = intPtr
		System.Int64 local13 = 1
		Unity.Entities.ComponentType[] local14 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalUser>()
		local14[0] = componentType

		[instruction error - managed method being called is null]
		System.Int64 local17 = 1
		this._SingletonEntityQuery_LocalUser_52 = constant27
		Unity.Entities.ComponentType[] local18 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.ClientNetworkState>()
		local18[0] = componentType2

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_ClientNetworkState_53 = constant34
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SerializeAndSendUserInputSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForIsInSafeSpace_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalCharacter>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Team>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CanFly>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SerializeAndSendUserInputSystem
	static System.Void Initialize$<>c__DisplayClass_IsInSafeSpace_LambdaJob0_RunWithoutJobSystem_00002B43$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



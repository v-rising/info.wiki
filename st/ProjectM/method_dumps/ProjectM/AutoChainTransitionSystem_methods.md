Type: AutoChainTransitionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.AutoChainTransitionSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.SpawnBarrier existingSystem = world.GetExistingSystem<ProjectM.SpawnBarrier>()
		this._SpawnBarrier = existingSystem

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerTime = constant12

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor2 = SingletonAccessor`1.Create()
		ulong local10 = 0
		this._SpawnChainDebugEnabled = constant16
		System.Int32 4 = 4
		System.Int32 1 = 1

		..ctor(4, 1) //(Allocator allocator, NativeArrayOptions options)
		this._EventsWrittenPerFrame = local10
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AutoChainTransitionSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AutoChainTransitionSystem
	System.Void OnUpdate()
		ulong local2 = 0

		System.Boolean boolean = .HasSingleton()

		if (boolean != False)

		    T singleton = .GetSingleton()

		    System.Boolean boolean2 = .HasSingleton()
		    ProjectM.SpawnBarrier _SpawnBarrier = this._SpawnBarrier

		    [instruction error - managed method being called is null]
		    Unity.Collections.NativeReference`1<System.Int32> _EventsWrittenPerFrame = this._EventsWrittenPerFrame
		    ulong local9 = 0

		    .Value = local9

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		    Unity.Jobs.JobHandle dependency = .Dependency

		    .ScheduleTimeInitialize(this, local2) //(AutoChainTransitionSystem componentSystem, <>c__DisplayClass7_0& displayClass)
		    Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery

		    Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.AutoChainTransitionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()

		    base.set_Dependency()
		    ProjectM.SpawnBarrier _SpawnBarrier2 = this._SpawnBarrier

		    Unity.Jobs.JobHandle dependency2 = .Dependency

		    _SpawnBarrier2.AddJobHandleForProducer()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AutoChainTransitionSystem
	static System.Boolean TryProgressAutoChainTransitionTarget(System.Int32 currentIndex, ProjectM.SpawnChainData/SpawnChainConstants chainConstants, ProjectM.SpawnChainData/SpawnChainInstance& chainInstance, System.Boolean stopAtMainElement, System.Boolean skipNextLifetime, System.Double surplusLifeTime, System.Int32& transitionFromElementIndex, System.Int32& resultingTargetElementIndex, ProjectM.SpawnChainData/TransitionId& transitionWithId, System.Double& durationToPassForward)
		ulong local11 = 0

		ProjectM.SpawnChainBlobAsset value = .Value

		if (currentIndex < )

		    ProjectM.SpawnChainBlobAsset value2 = .Value

		    ProjectM.SpawnChainBlobAsset/ChainElement item = value2.Item

		    ProjectM.SpawnChainBlobAsset value3 = value2.Value
		    System.Int32 mainElementIndex = value3.MainElementIndex

		    if (stopAtMainElement == False)

		        if (item.UseAutoTransition != local11)

		            if (value3 == 0)

		                if (value3 > 0)
		                    ulong local19 = 0
		                    value3.ChainElements = currentIndex
		                    value3.ChainElements = local19
		                    value3.MainElementIndex = local19
		                    value3. = local19
		                    value3. = local19
		                    ulong local20 = 0
		                    return local20
		                endif
                        

		                if (value3 != 0)
                            goto INSN_184943B12
                        endif

		                INSN_184943B12:
		                System.Int32 chainElementTransitionIndex = item.AutoTransitionData.ChainElementTransitionIndex

		                ProjectM.SpawnChainBlobAsset/ChainElementTransition item2 = item.Item

		                if (item2.EndOfChainTransition == local11)
                            goto INSN_184943B5D
                        endif

		                if (constant21 != local11)
                            goto INSN_184943B5D
                        endif
		                item2.TransitionId = currentIndex
		                ProjectM.AutoChainTransitionConstants autoTransitionData = item.AutoTransitionData
		                  = item.
		                item2.TransitionId = autoTransitionData
		                item2. = 

		                INSN_184943B5D:

		                System.Boolean boolean = ProjectM.AutoChainTransitionSystem.TryProgressAutoChainTransitionTarget()

		                if (boolean != False)
                            goto INSN_184943BE7
                        endif
		                boolean.m_value = currentIndex
		                ProjectM.AutoChainTransitionConstants autoTransitionData2 = item.AutoTransitionData
		                  = item.
		                boolean.m_value = autoTransitionData2
		                boolean. = 
		                System.Int32 chainElementTransitionIndex2 = item.AutoTransitionData.ChainElementTransitionIndex

		                ProjectM.SpawnChainBlobAsset/ChainElementTransition item3 = item.Item
		                System.Int32 chainElementIndexToSpawn = item3.ChainElementIndexToSpawn

		                INSN_184943BE7:
		                chainElementIndexToSpawn.m_value = 1
		            endif
                    
		            ulong local30 = 0
		            value3.ChainElements = currentIndex
		            value3.ChainElements = local30
		            value3.MainElementIndex = local30
		            value3. = local30
		            value3. = local30
		        endif
                
		        ulong local32 = 0
		        value.ChainElements = local11
		        value.ChainElements = local11
		        value.ChainElements = local32
		        value.MainElementIndex = local32
		        value. = local32
		        value. = local32



	Generated Pseudocode:

	Declaring Type: ProjectM.AutoChainTransitionSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AutoChainTransitionSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.AutoChainTransitionSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		this.<>OnUpdate_LambdaJob0_entityQuery = constant2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AutoChainTransitionSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.AutoChainInstanceData>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.SpawnChainData/SpawnChainConstants>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.SpawnChainData/SpawnChainInstance>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.SpawnChainData/ActiveChildElement>()
		local4[3] = componentType4
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local9 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadWrite<Unity.Entities.DestroyTag>()
		local9[0] = componentType5
		entityQueryDesc.None = local9

		[instruction error - managed method being called is null]
		componentSystem. = constant41
		return componentSystem
		throw new System.NullReferenceException()



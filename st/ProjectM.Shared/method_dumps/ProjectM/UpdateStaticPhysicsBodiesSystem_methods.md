Type: UpdateStaticPhysicsBodiesSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateStaticPhysicsBodiesSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		Unity.Physics.Systems.BuildStaticPhysicsWorld existingSystem = world.GetExistingSystem<Unity.Physics.Systems.BuildStaticPhysicsWorld>()
		this._BuildStaticPhysicsWorld = existingSystem
		Unity.Entities.EntityQueryDesc[] local4 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Physics.PhysicsCollider>()
		local5[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.Exclude<Unity.Physics.Systems.StaticPhysicsWorldBodyIndex>()
		local5[1] = componentType2
		System.Int32 27 = 27

		Unity.Entities.EntityQueryDesc entityQueryDesc = SystemUtilities.CreateEntityQueryDesc(27, local5) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc != 0)

		    if (entityQueryDesc == 0)
                goto INSN_180FE6AC6
            endif
		endif
        
		local4[0] = entityQueryDesc

		[instruction error - managed method being called is null]
		this._InvalidBodiesDebugQuery = constant32
		Unity.Entities.ComponentType[] local11 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Physics.PhysicsCollider>()
		local11[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Unity.Physics.Systems.StaticPhysicsWorldBodyIndex>()
		local11[1] = componentType4

		[instruction error - managed method being called is null]
		this._ActiveBodiesQuery = constant41
		Unity.Entities.ComponentType[] local15 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<Unity.Physics.PhysicsCollider>()
		local15[0] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.Exclude<ProjectM.Shared.StaticPhysicsCollider>()
		local15[1] = componentType6

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.Exclude<Unity.Entities.StaticSceneTag>()
		local15[2] = componentType7

		[instruction error - managed method being called is null]
		this._BodiesToUpdateQuery = constant53
		return
		throw new System.NullReferenceException()

		INSN_180FE6AC6:



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateStaticPhysicsBodiesSystem
	System.Void OnUpdate()
		ulong local1 = 0
		System.Int32 100 = 100
		System.Int32 120 = 120

		base.CompleteDependency()

		System.Boolean isEmptyIgnoreFilter = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter == False)
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		    if (nativeArray > 0)
		        System.Void* local12 = nativeArray.m_Buffer
		        local13 = _InvalidBodiesDebugQuery

		        System.String string = System.String.Format("Detected entity {0} that had PhysicsCollider but didn't have {1}. Please make sure that all manually created physicscolliders have this added to them, with the initial body index being -1", local13, "StaticPhysicsWorldBodyIndex") //(String format, Object arg0, Object arg1)

		        UnityEngine.Debug.LogError(string) //(Object message)

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        System.Boolean boolean = this.AddComponentData<Unity.Physics.Systems.StaticPhysicsWorldBodyIndex>()
		    endif
            
		    Unity.Physics.Systems.BuildStaticPhysicsWorld _BuildStaticPhysicsWorld = this._BuildStaticPhysicsWorld

		    Unity.Collections.NativeList`1<Unity.Physics.RigidBody> newRigidBodies = .GetNewRigidBodies()

		    .Complete()
		    Unity.Physics.Systems.BuildStaticPhysicsWorld _BuildStaticPhysicsWorld2 = this._BuildStaticPhysicsWorld

		    Unity.Collections.NativeArray`1<System.Boolean> activeBodiesArray = .GetActiveBodiesArray()

		    .Complete()
		    Unity.Physics.Systems.BuildStaticPhysicsWorld _BuildStaticPhysicsWorld3 = this._BuildStaticPhysicsWorld

		    Unity.Collections.NativeList`1<Unity.Physics.RigidBody> rigidBodiesToUpdate = .GetRigidBodiesToUpdate()

		    .Complete()

		    Unity.Entities.EntityTypeHandle entityTypeHandle = base.GetEntityTypeHandle()

		    Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.LocalToWorld> componentTypeHandle = .GetComponentTypeHandle<Unity.Transforms.LocalToWorld>()

		    Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Parent> componentTypeHandle2 = .GetComponentTypeHandle<Unity.Transforms.Parent>()

		    Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Translation> componentTypeHandle3 = .GetComponentTypeHandle<Unity.Transforms.Translation>()

		    Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Rotation> componentTypeHandle4 = .GetComponentTypeHandle<Unity.Transforms.Rotation>()

		    Unity.Entities.ComponentTypeHandle`1<Unity.Physics.PhysicsCollider> componentTypeHandle5 = .GetComponentTypeHandle<Unity.Physics.PhysicsCollider>()

		    Unity.Entities.ComponentTypeHandle`1<Unity.Physics.PhysicsCustomTags> componentTypeHandle6 = .GetComponentTypeHandle<Unity.Physics.PhysicsCustomTags>()

		    Unity.Entities.ComponentTypeHandle`1<Unity.Physics.Systems.StaticPhysicsWorldBodyIndex> componentTypeHandle7 = .GetComponentTypeHandle<Unity.Physics.Systems.StaticPhysicsWorldBodyIndex>()
		    Unity.Entities.EntityQuery _ActiveBodiesQuery = this._ActiveBodiesQuery

		    Unity.Jobs.JobHandle dependency = .Dependency

		    Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.UpdateStaticPhysicsBodiesSystem/UpdateRigidBodyRegistration>()

		    base.set_Dependency()
		    Unity.Entities.EntityQuery _BodiesToUpdateQuery = this._BodiesToUpdateQuery

		    Unity.Jobs.JobHandle dependency2 = .Dependency

		    Unity.Jobs.JobHandle jobHandle2 = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.UpdateStaticPhysicsBodiesSystem/UpdateRigidBodies>()

		    base.set_Dependency()
		    Unity.Physics.Systems.BuildStaticPhysicsWorld _BuildStaticPhysicsWorld4 = this._BuildStaticPhysicsWorld

		    Unity.Jobs.JobHandle dependency3 = .Dependency

		    _BuildStaticPhysicsWorld4.AddInputDependency()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateStaticPhysicsBodiesSystem
	System.Void DebugInvalidBodies()

		System.Boolean isEmptyIgnoreFilter = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter == False)
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		    if (nativeArray > 0)
		        System.Void* local7 = nativeArray.m_Buffer

		        System.String string = System.String.Format()

		        UnityEngine.Debug.LogError(string) //(Object message)

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        System.Boolean boolean = .AddComponentData<Unity.Physics.Systems.StaticPhysicsWorldBodyIndex>()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateStaticPhysicsBodiesSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateStaticPhysicsBodiesSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return



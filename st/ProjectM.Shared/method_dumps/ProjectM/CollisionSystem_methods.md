Type: CollisionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.CollisionSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		Unity.Physics.Systems.BuildPhysicsWorld existingSystem = world.GetExistingSystem<Unity.Physics.Systems.BuildPhysicsWorld>()
		this._BuildPhysicsWorld = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.BeforeCollisionBarrier existingSystem2 = world2.GetExistingSystem<ProjectM.BeforeCollisionBarrier>()
		this._BeforeCollisionBarrier = existingSystem2

		Unity.Entities.World world3 = base.World

		Unity.Physics.Systems.BuildStaticPhysicsWorld existingSystem3 = world3.GetExistingSystem<Unity.Physics.Systems.BuildStaticPhysicsWorld>()
		this._StaticBodyWorld = existingSystem3

		Unity.Entities.World world4 = base.World

		System.Boolean isServerWorld = ProjectM.WorldUtility.IsServerWorld(world4) //(World world)
		this._IsServer = isServerWorld
		ulong local15 = 0

		base.Enabled = local15
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CollisionSystem
	Unity.Physics.CollisionWorld GetCollisionWorldAndComplete()
		ulong local1 = 0

		if (this._IsServer == local1)
		    Unity.Physics.Systems.BuildPhysicsWorld _BuildPhysicsWorld = this._BuildPhysicsWorld
		    Unity.Jobs.JobHandle m_OutputDependency = _BuildPhysicsWorld.m_OutputDependency

		    .Complete()
		    Unity.Physics.Systems.BuildPhysicsWorld _BuildPhysicsWorld2 = this._BuildPhysicsWorld
		    return constant4
		endif
        
		Unity.Physics.Systems.BuildStaticPhysicsWorld _StaticBodyWorld = this._StaticBodyWorld

		Unity.Jobs.JobHandle outputDependency = .GetOutputDependency()

		.Complete()
		endwhile
    
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CollisionSystem
	Unity.Physics.CollisionWorld GetCollisionWorldAsync(Unity.Jobs.JobHandle& collisionWorldDeps)

		if (this._IsServer == False)
		    Unity.Physics.Systems.BuildPhysicsWorld _BuildPhysicsWorld = this._BuildPhysicsWorld
		    Unity.Jobs.JobHandle m_OutputDependency = _BuildPhysicsWorld.m_OutputDependency
		    collisionWorldDeps.jobGroup = m_OutputDependency
		    Unity.Physics.Systems.BuildPhysicsWorld _BuildPhysicsWorld2 = this._BuildPhysicsWorld
		    return constant5
		endif
        
		Unity.Physics.Systems.BuildStaticPhysicsWorld _StaticBodyWorld = this._StaticBodyWorld

		Unity.Jobs.JobHandle outputDependency = .GetOutputDependency()
		collisionWorldDeps.jobGroup = constant8
		endwhile
    
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CollisionSystem
	System.Void AddCollisionWorldDependency(Unity.Jobs.JobHandle dependency)
		ProjectM.BeforeCollisionBarrier _BeforeCollisionBarrier = this._BeforeCollisionBarrier

		_BeforeCollisionBarrier.AddPhysicsJobHandle()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CollisionSystem
	System.Void Update()



	Generated Pseudocode:

	Declaring Type: ProjectM.CollisionSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CollisionSystem
	System.Void OnCreateForCompiler()

		this.Update()
		return



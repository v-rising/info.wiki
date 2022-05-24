Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HitCastColliderSystem_OnSpawn/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.HitTrigger>& hitTriggers, Unity.Entities.DynamicBuffer`1<ProjectM.HitColliderCast>& hitColliderCasts, Unity.Transforms.Rotation& rotation)
		System.Int32 104 = 104
		ulong local6 = 0

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item
		      = .
		      = .
		      = .
		      = .
		      = .

		    if (constant15 == 1)

		        System.Int32 length2 = hitTriggers.Length
		        Unity.Entities.ComponentDataFromEntity`1<ProjectM.Immaterial> getImmaterial = this.getImmaterial
		        Unity.Entities.LookupCache m_Cache = this.getImmaterial.m_Cache
		        length2. = getImmaterial
		        length2. = m_Cache
		        length2. = getImmaterial
		        length2. = m_Cache
		        length2. = getImmaterial
		        length2. = m_Cache
		        length2. = getImmaterial
		        length2. = m_Cache

		        if (constant15 == 1)
		            length2.m_value = getImmaterial
		            length2. = m_Cache
		            length2. = getImmaterial
		            length2. = m_Cache
		              = this.
		            length2. = getImmaterial
		            length2. = constant18
		            this.collisionFuncs = constant23
		              = this.
		            this.collisionFuncs = m_Cache
		              = this.
		            this.collisionFuncs = constant23
		              = this.
		            this.collisionFuncs = m_Cache
		              = this.
		            this.collisionFuncs = constant23
		              = this.
		            this.collisionFuncs = m_Cache
		              = this.
		            this.collisionFuncs = constant23
		            this.collisionFuncs = m_Cache
		              = length2.
		            this.collisionFuncs = constant24
		              = length2.
		            this.collisionFuncs = m_Cache
		              = length2.
		            this.collisionFuncs = constant24
		              = length2.
		            this.collisionFuncs = m_Cache
		              = length2.
		            this.collisionFuncs = constant24
		              = length2.
		            System.Boolean showDebug = this.showDebug
		            this.collisionFuncs = m_Cache
		            this.collisionFuncs = constant24

		            ProjectM.Gameplay.Systems.HitColliderCastHelper.DoCollisionCasts()

		            System.Int32 length3 = hitTriggers.Length

		            .Add()
		        endif
                
		        local6 += 1

		        System.Int32 length4 = .Length
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HitCastColliderSystem_OnSpawn/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.HitCastColliderSystem_OnSpawn/<>c__DisplayClass4_0& displayClass)
		  = displayClass.
		this.collisionWorld = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = 
		this. = constant1
		  = displayClass.
		il2cppMethodInfo. = constant1
		il2cppMethodInfo. = 
		il2cppMethodInfo. = constant1
		il2cppMethodInfo. = 
		il2cppMethodInfo. = constant1
		il2cppMethodInfo. = 
		il2cppMethodInfo. = constant1
		Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit> hits = displayClass.hits
		il2cppMethodInfo. = 
		this.hits = hits
		Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit> directionalShieldHits = displayClass.directionalShieldHits
		this.directionalShieldHits = directionalShieldHits
		Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit> terrainHits = displayClass.terrainHits
		this.terrainHits = terrainHits
		Unity.Collections.NativeList`1<ProjectM.Gameplay.Systems.AoETarget> targets = displayClass.targets
		this.targets = targets
		Unity.Collections.NativeList`1<ProjectM.Physics.PhysicsCastResult> results = displayClass.results
		this.results = results
		System.Int64 local7 = 3
		this.collisionFuncs = results
		this.collisionFuncs = 
		this.collisionFuncs = results
		this.collisionFuncs = 
		this.collisionFuncs = results
		this.collisionFuncs = 
		this.collisionFuncs = results
		this.collisionFuncs = 
		this.collisionFuncs = results
		this.collisionFuncs = 
		this.collisionFuncs = results
		System.Boolean showDebug = displayClass.showDebug
		this.collisionFuncs = 
		this.showDebug = showDebug
		Unity.Entities.LookupCache m_Cache = displayClass.getImmaterial.m_Cache
		this.collisionFuncs = results
		this.collisionFuncs = local7
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Immaterial> getImmaterial = displayClass.getImmaterial
		this.getImmaterial = getImmaterial
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Physics.PhysicsParent> getPhysicsParent = displayClass.getPhysicsParent
		this.getImmaterial.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = displayClass.getPhysicsParent.m_Cache
		this.getPhysicsParent = getPhysicsParent
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpellBlockWhileImmaterial> getSBWhileImmaterial = displayClass.getSBWhileImmaterial
		this.getPhysicsParent.m_Cache = m_Cache2
		Unity.Entities.LookupCache m_Cache3 = displayClass.getSBWhileImmaterial.m_Cache
		this.getSBWhileImmaterial = getSBWhileImmaterial
		Unity.Collections.NativeList`1<ProjectM.Gameplay.Systems.HitTriggerEvent> newHitTriggers = displayClass.newHitTriggers
		this.getSBWhileImmaterial.m_Cache = m_Cache3
		this.newHitTriggers = newHitTriggers
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HitCastColliderSystem_OnSpawn/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.HitCastColliderSystem_OnSpawn/<>c__DisplayClass4_0& displayClass)
		  = this.
		displayClass.collisionWorld = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = 
		displayClass. = constant1
		  = this.
		il2cppMethodInfo. = constant1
		il2cppMethodInfo. = 
		il2cppMethodInfo. = constant1
		il2cppMethodInfo. = 
		il2cppMethodInfo. = constant1
		il2cppMethodInfo. = 
		il2cppMethodInfo. = constant1
		Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit> hits = this.hits
		il2cppMethodInfo. = 
		displayClass.hits = hits
		Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit> directionalShieldHits = this.directionalShieldHits
		displayClass.directionalShieldHits = directionalShieldHits
		Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit> terrainHits = this.terrainHits
		displayClass.terrainHits = terrainHits
		Unity.Collections.NativeList`1<ProjectM.Gameplay.Systems.AoETarget> targets = this.targets
		displayClass.targets = targets
		Unity.Collections.NativeList`1<ProjectM.Physics.PhysicsCastResult> results = this.results
		System.Int64 local7 = 3
		displayClass.results = results
		displayClass.collisionFuncs = results
		displayClass.collisionFuncs = 
		displayClass.collisionFuncs = results
		displayClass.collisionFuncs = 
		displayClass.collisionFuncs = results
		displayClass.collisionFuncs = 
		displayClass.collisionFuncs = results
		displayClass.collisionFuncs = 
		displayClass.collisionFuncs = results
		displayClass.collisionFuncs = 
		displayClass.collisionFuncs = results
		System.Boolean showDebug = this.showDebug
		displayClass.collisionFuncs = 
		displayClass.showDebug = showDebug
		Unity.Entities.LookupCache m_Cache = this.getImmaterial.m_Cache
		displayClass.collisionFuncs = results
		displayClass.collisionFuncs = local7
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Immaterial> getImmaterial = this.getImmaterial
		displayClass.getImmaterial = getImmaterial
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Physics.PhysicsParent> getPhysicsParent = this.getPhysicsParent
		displayClass.getImmaterial.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = this.getPhysicsParent.m_Cache
		displayClass.getPhysicsParent = getPhysicsParent
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpellBlockWhileImmaterial> getSBWhileImmaterial = this.getSBWhileImmaterial
		displayClass.getPhysicsParent.m_Cache = m_Cache2
		Unity.Entities.LookupCache m_Cache3 = this.getSBWhileImmaterial.m_Cache
		displayClass.getSBWhileImmaterial = getSBWhileImmaterial
		Unity.Collections.NativeList`1<ProjectM.Gameplay.Systems.HitTriggerEvent> newHitTriggers = this.newHitTriggers
		displayClass.getSBWhileImmaterial.m_Cache = m_Cache3
		displayClass.newHitTriggers = newHitTriggers
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HitCastColliderSystem_OnSpawn/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.HitCastColliderSystem_OnSpawn/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.HitColliderCast> runtime_hitColliderCasts = runtimes.runtime_hitColliderCasts
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HitCastColliderSystem_OnSpawn/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.HitCastColliderSystem_OnSpawn/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer2 = .For()

		    Unity.Transforms.Rotation rotation = .For(local6) //(Int32 i)
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HitCastColliderSystem_OnSpawn/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.HitCastColliderSystem_OnSpawn componentSystem, ProjectM.Gameplay.Systems.HitCastColliderSystem_OnSpawn/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(HitCastColliderSystem_OnSpawn componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HitCastColliderSystem_OnSpawn/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.HitCastColliderSystem_OnSpawn/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Gameplay.Systems.RunWithoutJobSystem_0000147B$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HitCastColliderSystem_OnSpawn/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.HitCastColliderSystem_OnSpawn/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.HitCastColliderSystem_OnSpawn/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.HitCastColliderSystem_OnSpawn/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return



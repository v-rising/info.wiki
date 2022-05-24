Type: ColliderCollisionConstraint


	Generated Pseudocode:

	Declaring Type: MagicaCloth.ColliderCollisionConstraint
	System.Void Create()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ColliderCollisionConstraint
	System.Void RemoveTeam(System.Int32 teamId)



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ColliderCollisionConstraint
	System.Void ChangeParam(System.Int32 teamId, System.Boolean useCollision)
		MagicaCloth.MagicaPhysicsManager Manager = this.<Manager>k__BackingField

		MagicaCloth.PhysicsManagerTeamData team = Manager.Team

		team.SetFlag(teamId, 32, useCollision) //(Int32 teamId, UInt32 flag, Boolean sw)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ColliderCollisionConstraint
	System.Void Release()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ColliderCollisionConstraint
	Unity.Jobs.JobHandle SolverConstraint(System.Int32 runCount, System.Single dtime, System.Single updatePower, System.Int32 iteration, Unity.Jobs.JobHandle jobHandle)
		  = runCount.

		MagicaCloth.PhysicsManagerParticleData particle = .Particle

		if (particle.colliderCount > 0)
		      = runCount.
		    ulong local8 = 0

		    MagicaCloth.PhysicsManagerParticleData particle2 = .Particle
		    MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.PhysicsManagerParticleData/ParticleFlag> flagList = particle2.flagList
		    Unity.Collections.NativeArray`1<T> nativeArray0 = flagList.nativeArray0
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle3 = .Particle
		    MagicaCloth.FixedChunkNativeArray`1<System.Int32> teamIdList = particle3.teamIdList
		    Unity.Collections.NativeArray`1<T> nativeArray02 = teamIdList.nativeArray0
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle4 = .Particle
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> radiusList = particle4.radiusList
		    Unity.Collections.NativeArray`1<T> nativeArray03 = radiusList.nativeArray0
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle5 = .Particle

		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> inNextPosList = particle5.InNextPosList
		    Unity.Collections.NativeArray`1<T> nativeArray04 = inNextPosList.nativeArray0
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle6 = particle5.Particle

		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> inNextRotList = particle6.InNextRotList
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle7 = particle6.Particle
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> posList = particle7.posList
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle8 = particle6.Particle
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> rotList = particle8.rotList
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle9 = particle6.Particle
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> localPosList = particle9.localPosList
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle10 = particle6.Particle
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> basePosList = particle10.basePosList
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle11 = particle6.Particle
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> baseRotList = particle11.baseRotList
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle12 = particle6.Particle
		    MagicaCloth.FixedChunkNativeArray`1<System.Int32> transformIndexList = particle12.transformIndexList
		      = runCount.

		    MagicaCloth.PhysicsManagerTeamData team = particle6.Team
		    MagicaCloth.FixedMultiNativeList`1<System.Int32> colliderList = team.colliderList
		      = runCount.

		    MagicaCloth.PhysicsManagerBoneData bone = particle6.Bone
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> boneSclList = bone.boneSclList
		      = runCount.

		    MagicaCloth.PhysicsManagerTeamData team2 = particle6.Team
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = team2.teamDataList
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle13 = particle6.Particle
		    MagicaCloth.FixedChunkNativeArray`1<System.Single> frictionList = particle13.frictionList
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle14 = particle6.Particle
		    MagicaCloth.FixedChunkNativeArray`1<System.Int32> collisionLinkIdList = particle14.collisionLinkIdList
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle15 = particle6.Particle
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> collisionNormalList = particle15.collisionNormalList
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle16 = particle6.Particle

		    System.Int32 length = particle16.Length
		    particle16.transformIndexList = constant71
		    particle16.transformIndexList = 
		    particle16.transformIndexList = constant71
		    particle16.transformIndexList = 
		    particle16.transformIndexList = constant71
		    particle16.transformIndexList = 
		    particle16.transformIndexList = constant71
		    particle16.transformIndexList = 

		    if (particle16 == 0)
		        particle16.transformIndexList = constant71
		        particle16.transformIndexList = 0

		        Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobParallelForExtensions.Schedule<MagicaCloth.ColliderCollisionConstraint/CollisionJob>()
		        this. = constant74
		        return this
		    endif
            
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ColliderCollisionConstraint
	System.Void .ctor()

		base..ctor()
		return



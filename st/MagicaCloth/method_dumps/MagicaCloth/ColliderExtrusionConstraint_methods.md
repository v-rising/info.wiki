Type: ColliderExtrusionConstraint


	Generated Pseudocode:

	Declaring Type: MagicaCloth.ColliderExtrusionConstraint
	System.Void Create()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ColliderExtrusionConstraint
	System.Void RemoveTeam(System.Int32 teamId)



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ColliderExtrusionConstraint
	System.Void Release()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ColliderExtrusionConstraint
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

		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> inNextPosList = particle4.InNextPosList
		    Unity.Collections.NativeArray`1<T> nativeArray03 = inNextPosList.nativeArray0
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle5 = particle4.Particle

		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> inNextRotList = particle5.InNextRotList
		    Unity.Collections.NativeArray`1<T> nativeArray04 = inNextRotList.nativeArray0
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle6 = particle5.Particle
		    MagicaCloth.FixedChunkNativeArray`1<System.Int32> collisionLinkIdList = particle6.collisionLinkIdList
		    Unity.Collections.NativeArray`1<T> nativeArray05 = collisionLinkIdList.nativeArray0
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle7 = particle5.Particle
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> posList = particle7.posList
		    Unity.Collections.NativeArray`1<T> nativeArray06 = posList.nativeArray0
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle8 = particle5.Particle
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> rotList = particle8.rotList
		    Unity.Collections.NativeArray`1<T> nativeArray07 = rotList.nativeArray0
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle9 = particle5.Particle
		    MagicaCloth.FixedChunkNativeArray`1<System.Single> frictionList = particle9.frictionList
		    Unity.Collections.NativeArray`1<T> nativeArray08 = frictionList.nativeArray0
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle10 = particle5.Particle
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> collisionNormalList = particle10.collisionNormalList
		    Unity.Collections.NativeArray`1<T> nativeArray09 = collisionNormalList.nativeArray0
		      = runCount.

		    MagicaCloth.PhysicsManagerTeamData team = particle5.Team
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = team.teamDataList
		    Unity.Collections.NativeArray`1<T> nativeArray010 = teamDataList.nativeArray0
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle11 = particle5.Particle

		    System.Int32 length = particle11.Length

		    Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobParallelForExtensions.Schedule<MagicaCloth.ColliderExtrusionConstraint/CollisionExtrusionJob>()
		    this. = constant53
		    return this
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ColliderExtrusionConstraint
	System.Void .ctor()

		base..ctor()
		return



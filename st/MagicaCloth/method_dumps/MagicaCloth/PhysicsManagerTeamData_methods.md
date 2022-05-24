Type: PhysicsManagerTeamData


	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Void Create()
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> fixedNativeList = new MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData>()

		fixedNativeList..ctor()
		this.teamDataList = fixedNativeList
		MagicaCloth.FixedNativeList`1<MagicaCloth.CurveParam> fixedNativeList2 = new MagicaCloth.FixedNativeList`1<MagicaCloth.CurveParam>()

		fixedNativeList2..ctor()
		this.teamMassList = fixedNativeList2
		MagicaCloth.FixedNativeList`1<MagicaCloth.CurveParam> fixedNativeList3 = new MagicaCloth.FixedNativeList`1<MagicaCloth.CurveParam>()

		fixedNativeList3..ctor()
		this.teamGravityList = fixedNativeList3
		MagicaCloth.FixedNativeList`1<MagicaCloth.CurveParam> fixedNativeList4 = new MagicaCloth.FixedNativeList`1<MagicaCloth.CurveParam>()

		fixedNativeList4..ctor()
		this.teamDragList = fixedNativeList4
		MagicaCloth.FixedNativeList`1<MagicaCloth.CurveParam> fixedNativeList5 = new MagicaCloth.FixedNativeList`1<MagicaCloth.CurveParam>()

		fixedNativeList5..ctor()
		this.teamMaxVelocityList = fixedNativeList5
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/WorldInfluence> fixedNativeList6 = new MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/WorldInfluence>()

		fixedNativeList6..ctor()
		this.teamWorldInfluenceList = fixedNativeList6
		MagicaCloth.FixedMultiNativeList`1<System.Int32> fixedMultiNativeList = new MagicaCloth.FixedMultiNativeList`1<System.Int32>()

		fixedMultiNativeList..ctor()
		this.colliderList = fixedMultiNativeList
		ulong local9 = 0
		ulong local10 = 0

		System.Int32 int32 = this.CreateTeam(local10, local9) //(PhysicsTeam team, UInt32 flag)
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Void Dispose()

		if (this.teamDataList != 0)
		    MagicaCloth.FixedMultiNativeList`1<System.Int32> colliderList = this.colliderList

		    colliderList.Dispose()
		    MagicaCloth.FixedNativeList`1<MagicaCloth.CurveParam> teamMassList = this.teamMassList

		    teamMassList.Dispose()
		    MagicaCloth.FixedNativeList`1<MagicaCloth.CurveParam> teamGravityList = this.teamGravityList

		    teamGravityList.Dispose()
		    MagicaCloth.FixedNativeList`1<MagicaCloth.CurveParam> teamDragList = this.teamDragList

		    teamDragList.Dispose()
		    MagicaCloth.FixedNativeList`1<MagicaCloth.CurveParam> teamMaxVelocityList = this.teamMaxVelocityList

		    teamMaxVelocityList.Dispose()
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/WorldInfluence> teamWorldInfluenceList = this.teamWorldInfluenceList

		    teamWorldInfluenceList.Dispose()
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = this.teamDataList

		    teamDataList.Dispose()
		    System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.PhysicsTeam> teamComponentDict = this.teamComponentDict

		    teamComponentDict.Clear()
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Int32 get_TeamCount()
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = this.teamDataList

		System.Int32 count = teamDataList.Count
		return count
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Int32 get_TeamLength()
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = this.teamDataList
		System.Int32 nativeLength = teamDataList.nativeLength
		return nativeLength
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Int32 get_ActiveTeamCount()
		System.Int32 activeTeamCount = this.activeTeamCount
		return activeTeamCount



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Int32 get_ColliderCount()

		if (constant1 == 0)
		endif
        
		MagicaCloth.FixedMultiNativeList`1<System.Int32> colliderList = this.colliderList

		if (colliderList == 0)
            goto INSN_181A7BF9F
        endif

		System.Int32 count = colliderList.Count
		return count

		INSN_181A7BF9F:
		ulong local3 = 0
		return local3



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Int32 get_NormalUpdateCount()
		System.Int32 normalUpdateCount = this.normalUpdateCount
		return normalUpdateCount



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Int32 get_PhysicsUpdateCount()
		System.Int32 physicsUpdateCount = this.physicsUpdateCount
		return physicsUpdateCount



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Int32 get_PauseCount()
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = this.teamDataList
		ulong local2 = 0

		while (local2 < )

		    T item = .Item
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    if (constant12 > 1)

		        if (constant12 > 256)
		            local2 += 1
		        endif
                
		        MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList2 = this.teamDataList
		        local2 += 1
		    endwhile
            
		    return local2
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Int32 CreateTeam(MagicaCloth.PhysicsTeam team, System.UInt32 flag)
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(team, local5) //(Object x, Object y)

		if (boolean != False)

		    if (team.updateMode == 1)
		    endif
            
		    ulong local10 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(team, local10) //(Object x, Object y)
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = this.teamDataList
		    local10.m_value = constant26
		    local10. = constant26
		    local10. = constant26
		    local10. = constant26
		    local10. = constant26
		    local10. = constant26
		    local10. = constant26
		    System.Int32 128 = 128

		    System.Int32 int32 = teamDataList.Add()
		    MagicaCloth.FixedNativeList`1<MagicaCloth.CurveParam> teamMassList = this.teamMassList
		    ulong local21 = 0

		    ..ctor(1) //(Single value)

		    System.Int32 int322 = teamMassList.Add(local21) //(T element)
		    MagicaCloth.FixedNativeList`1<MagicaCloth.CurveParam> teamGravityList = this.teamGravityList
		    ulong local24 = 0

		    System.Int32 int323 = teamGravityList.Add(local24) //(T element)
		    MagicaCloth.FixedNativeList`1<MagicaCloth.CurveParam> teamDragList = this.teamDragList

		    System.Int32 int324 = teamDragList.Add(local24) //(T element)
		    MagicaCloth.FixedNativeList`1<MagicaCloth.CurveParam> teamMaxVelocityList = this.teamMaxVelocityList

		    System.Int32 int325 = teamMaxVelocityList.Add(local24) //(T element)
		    ulong local32 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Equality(team, local32) //(Object x, Object y)

		    if (boolean3 == False)
                goto INSN_181A77AA7
            endif
		    ulong local34 = 0

		    ..ctor(1) //(Single value)
		    ulong local36 = 0

		    ..ctor(1) //(Single value)

		    INSN_181A77AA7:
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/WorldInfluence> teamWorldInfluenceList = this.teamWorldInfluenceList
		      = local32.
		      = local32.
		      = local32.
		      = local32.
		      = local32.
		      = local32.
		      = local32.
		      = local32.
		      = local32.
		      = local32.
		      = local32.

		    System.Int32 int326 = teamWorldInfluenceList.Add()
		    System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.PhysicsTeam> teamComponentDict = this.teamComponentDict
		    throw new System.NullReferenceException()
		    ulong local43 = 0

		    System.Boolean boolean4 = UnityEngine.Object.op_Inequality(team, local43) //(Object x, Object y)

		    if (boolean4 == False)
                goto INSN_181A77B99
            endif

		    INSN_181A77B99:
		    return int32
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Void RemoveTeam(System.Int32 teamId)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = this.teamDataList

		teamDataList.Remove(teamId) //(Int32 index)
		MagicaCloth.FixedNativeList`1<MagicaCloth.CurveParam> teamMassList = this.teamMassList

		teamMassList.Remove(teamId) //(Int32 index)
		MagicaCloth.FixedNativeList`1<MagicaCloth.CurveParam> teamGravityList = this.teamGravityList

		teamGravityList.Remove(teamId) //(Int32 index)
		MagicaCloth.FixedNativeList`1<MagicaCloth.CurveParam> teamDragList = this.teamDragList

		teamDragList.Remove(teamId) //(Int32 index)
		MagicaCloth.FixedNativeList`1<MagicaCloth.CurveParam> teamMaxVelocityList = this.teamMaxVelocityList

		teamMaxVelocityList.Remove(teamId) //(Int32 index)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/WorldInfluence> teamWorldInfluenceList = this.teamWorldInfluenceList

		teamWorldInfluenceList.Remove(teamId) //(Int32 index)
		System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.PhysicsTeam> teamComponentDict = this.teamComponentDict

		System.Boolean boolean = teamComponentDict.Remove(teamId) //(TKey key)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Void SetEnable(System.Int32 teamId, System.Boolean sw)

		this.SetFlag(teamId, 1, sw) //(Int32 teamId, UInt32 flag, Boolean sw)

		this.SetFlag(teamId, 0x20000, sw) //(Int32 teamId, UInt32 flag, Boolean sw)

		this.SetFlag(teamId, 0x10000, sw) //(Int32 teamId, UInt32 flag, Boolean sw)
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Boolean IsValid(System.Int32 teamId)
		return teamId



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Boolean IsValidData(System.Int32 teamId)
		ulong local2 = 0
		return local2
		System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.PhysicsTeam> teamComponentDict = this.teamComponentDict

		System.Boolean boolean = teamComponentDict.ContainsKey()
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Boolean IsActive(System.Int32 teamId)
		ulong local2 = 0
		return local2
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = this.teamDataList

		T item = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		return item
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Void SetFlag(System.Int32 teamId, System.UInt32 flag, System.Boolean sw)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = this.teamDataList

		T item = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		if (sw == False)
		else
		endif
        

		if (teamDataList == item)
            goto INSN_181A7A929
        endif

		INSN_181A7A929:
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList2 = this.teamDataList
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Boolean IsFlag(System.Int32 teamId, System.UInt32 flag)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = this.teamDataList

		T item = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		ulong local5 = 0
		return local5
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Void SetParticleChunk(System.Int32 teamId, MagicaCloth.ChunkData chunk)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = this.teamDataList

		T item = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList2 = this.teamDataList
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Void SetFriction(System.Int32 teamId, System.Single dynamicFriction, System.Single staticFriction)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = this.teamDataList

		T item = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList2 = this.teamDataList
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Void SetMass(System.Int32 teamId, MagicaCloth.BezierParam mass)
		MagicaCloth.FixedNativeList`1<MagicaCloth.CurveParam> teamMassList = this.teamMassList
		ulong local4 = 0

		..ctor(mass) //(BezierParam bezier)

		teamMassList.set_Item(teamId, local4) //(Int32 index, T value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Void SetGravity(System.Int32 teamId, MagicaCloth.BezierParam gravity)
		MagicaCloth.FixedNativeList`1<MagicaCloth.CurveParam> teamGravityList = this.teamGravityList
		ulong local4 = 0

		..ctor(gravity) //(BezierParam bezier)

		teamGravityList.set_Item(teamId, local4) //(Int32 index, T value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Void SetGravityDirection(System.Int32 teamId, Unity.Mathematics.float3 dir)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = this.teamDataList

		T item = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList2 = this.teamDataList
		System.Single single = dir.z
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Void SetDrag(System.Int32 teamId, MagicaCloth.BezierParam drag)
		MagicaCloth.FixedNativeList`1<MagicaCloth.CurveParam> teamDragList = this.teamDragList
		ulong local4 = 0

		..ctor(drag) //(BezierParam bezier)

		teamDragList.set_Item(teamId, local4) //(Int32 index, T value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Void SetMaxVelocity(System.Int32 teamId, MagicaCloth.BezierParam maxVelocity)
		MagicaCloth.FixedNativeList`1<MagicaCloth.CurveParam> teamMaxVelocityList = this.teamMaxVelocityList
		ulong local4 = 0

		..ctor(maxVelocity) //(BezierParam bezier)

		teamMaxVelocityList.set_Item(teamId, local4) //(Int32 index, T value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Void SetExternalForce(System.Int32 teamId, System.Single massInfluence, System.Single windInfluence, System.Single windRandomScale)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = this.teamDataList

		T item = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList2 = this.teamDataList
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Void SetWorldInfluence(System.Int32 teamId, System.Single maxSpeed, System.Single maxRotatinSpeed, MagicaCloth.BezierParam moveInfluence, MagicaCloth.BezierParam rotInfluence, System.Boolean resetTeleport, System.Single teleportDistance, System.Single teleportRotation, System.Single resetStabilizationTime, MagicaCloth.ClothParams/TeleportMode teleportMode, MagicaCloth.BezierParam clampRotation, System.Single clampRotatinVelocityLimit)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/WorldInfluence> teamWorldInfluenceList = this.teamWorldInfluenceList

		T item = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		ulong local16 = 0

		..ctor()
		ulong local17 = 0

		..ctor()
		ulong local19 = 0
		ulong local20 = 0

		..ctor()
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/WorldInfluence> teamWorldInfluenceList2 = this.teamWorldInfluenceList
		local19.m_value = local20
		local19. = 
		local19. = local20
		local19. = 
		local19. = local20
		local19. = 
		local19. = local20
		local19. = 
		local19. = local20
		local19. = 
		local19. = local20
		local19. = local20

		teamWorldInfluenceList2.set_Item(teamId, local19) //(Int32 index, T value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Void SetWorldInfluence(System.Int32 teamId, System.Single maxSpeed, System.Single maxRotationSpeed, MagicaCloth.BezierParam moveInfluence, MagicaCloth.BezierParam rotInfluence)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/WorldInfluence> teamWorldInfluenceList = this.teamWorldInfluenceList

		T item = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		ulong local9 = 0

		..ctor()
		ulong local10 = 0

		..ctor()
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/WorldInfluence> teamWorldInfluenceList2 = this.teamWorldInfluenceList

		teamWorldInfluenceList2.set_Item()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Void SetAfterTeleport(System.Int32 teamId, System.Boolean resetTeleport, System.Single teleportDistance, System.Single teleportRotation, MagicaCloth.ClothParams/TeleportMode teleportMode)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/WorldInfluence> teamWorldInfluenceList = this.teamWorldInfluenceList

		T item = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/WorldInfluence> teamWorldInfluenceList2 = this.teamWorldInfluenceList

		teamWorldInfluenceList2.set_Item()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Void SetStabilizationTime(System.Int32 teamId, System.Single resetStabilizationTime)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/WorldInfluence> teamWorldInfluenceList = this.teamWorldInfluenceList

		T item = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/WorldInfluence> teamWorldInfluenceList2 = this.teamWorldInfluenceList

		teamWorldInfluenceList2.set_Item()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Void ResetWorldInfluenceTarget(System.Int32 teamId, UnityEngine.Transform target)

		UnityEngine.Vector3 position = .position
		System.Single single = position.z

		[instruction error - managed method being called is null]
		  = single.

		UnityEngine.Quaternion rotation = .rotation

		[instruction error - managed method being called is null]
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/WorldInfluence> teamWorldInfluenceList = this.teamWorldInfluenceList

		T item = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/WorldInfluence> teamWorldInfluenceList2 = this.teamWorldInfluenceList

		teamWorldInfluenceList2.set_Item()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Void SetClampRotation(System.Int32 teamId, MagicaCloth.BezierParam clampRotation, System.Single velocityLimit)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/WorldInfluence> teamWorldInfluenceList = this.teamWorldInfluenceList

		T item = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		ulong local7 = 0

		..ctor(clampRotation) //(BezierParam bezier)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/WorldInfluence> teamWorldInfluenceList2 = this.teamWorldInfluenceList

		teamWorldInfluenceList2.set_Item()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Void SetSelfCollisionRange(System.Int32 teamId, System.Single range)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = this.teamDataList

		T item = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList2 = this.teamDataList
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Void SetBoneIndex(System.Int32 teamId, System.Int32 boneIndex, UnityEngine.Vector3 initScale)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = this.teamDataList
		boneIndex = teamId

		T item = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		System.Single single = initScale.z

		[instruction error - managed method being called is null]
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList2 = this.teamDataList
		  = single.
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Void AddCollider(System.Int32 teamId, System.Int32 particleIndex)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = this.teamDataList
		ulong local4 = 0
		particleIndex = teamId

		T item = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		System.Boolean isValid = .IsValid()

		if (isValid == False)
		    MagicaCloth.FixedMultiNativeList`1<System.Int32> colliderList = this.colliderList

		    MagicaCloth.ChunkData chunkData = .AddChunk()
		else
		endif
        
		MagicaCloth.FixedMultiNativeList`1<System.Int32> colliderList2 = this.colliderList

		MagicaCloth.ChunkData chunkData2 = .AddData()
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList2 = this.teamDataList
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Void RemoveCollider(System.Int32 teamId, System.Int32 particleIndex)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = this.teamDataList
		ulong local4 = 0
		particleIndex = teamId

		T item = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		System.Boolean isValid = .IsValid()

		if (isValid != False)
		    MagicaCloth.FixedMultiNativeList`1<System.Int32> colliderList = this.colliderList

		    MagicaCloth.ChunkData chunkData = .RemoveData()
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList2 = this.teamDataList
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Void RemoveCollider(System.Int32 teamId)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = this.teamDataList
		ulong local3 = 0

		T item = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		System.Boolean isValid = .IsValid()

		if (isValid != False)
		    MagicaCloth.FixedMultiNativeList`1<System.Int32> colliderList = this.colliderList

		    colliderList.RemoveChunk()
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList2 = this.teamDataList
		    ulong local10 = 0
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Void ResetFuturePredictionCollidere(System.Int32 teamId)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = this.teamDataList
		ulong local3 = 0

		T item = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		System.Boolean isValid = .IsValid()

		if (isValid != False)
		    MagicaCloth.FixedMultiNativeList`1<System.Int32> colliderList = this.colliderList
		    System.Action`1<System.Int32> <>9__68_0 = MagicaCloth.PhysicsManagerTeamData/<>c.<>9__68_0

		    if (<>9__68_0 == 0)
		        MagicaCloth.PhysicsManagerTeamData/<>c <>c = MagicaCloth.PhysicsManagerTeamData/<>c.<>9
		        System.Action`1<System.Int32> action = new System.Action`1<System.Int32>()

		        action..ctor(<>c, {'<ResetFuturePredictionCollidere>b__68_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		         += 8
		        MagicaCloth.PhysicsManagerTeamData/<>c.<>9 = action
		    endif
            

		    colliderList.Process()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Void SetTimeScale(System.Int32 teamId, System.Single timeScale)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = this.teamDataList

		T item = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		System.Single single = UnityEngine.Mathf.Clamp01(timeScale) //(Single value)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList2 = this.teamDataList
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Single GetTimeScale(System.Int32 teamId)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = this.teamDataList

		T item = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		return constant11
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Void SetBlendRatio(System.Int32 teamId, System.Single blendRatio)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = this.teamDataList

		T item = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		System.Single single = UnityEngine.Mathf.Clamp01(blendRatio) //(Single value)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList2 = this.teamDataList
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Single GetBlendRatio(System.Int32 teamId)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = this.teamDataList

		T item = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		return constant11
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Void SetImpactForce(System.Int32 teamId, Unity.Mathematics.float3 force, MagicaCloth.PhysicsManagerTeamData/ForceMode mode)
		System.Int32 local4 = mode.value__
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = this.teamDataList

		T item = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList2 = this.teamDataList
		System.Single single = force.z
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Void ResetStabilizationTime(System.Int32 teamId, System.Single resetStabilizationTime)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = this.teamDataList

		T item = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		ulong local5 = 0

		if (resetStabilizationTime < local5)
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/WorldInfluence> teamWorldInfluenceList = this.teamWorldInfluenceList

		    T item2 = .Item
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		else
		endif
        
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList2 = this.teamDataList
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Void SetUpdateMode(System.Int32 teamId, MagicaCloth.PhysicsTeam/TeamUpdateMode updateMode)
		System.Int32 local3 = updateMode.value__
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = this.teamDataList

		T item = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		if (local3 == 0)
		else

		    if (local3 == 1)
		    endif
            
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList2 = this.teamDataList
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Void ChangeUseUnityPhysics(System.Int32 teamId, System.Boolean sw)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = this.teamDataList

		T item = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		MagicaCloth.PhysicsManagerBoneData bone = base.Bone

		bone.ChangeUnityPhysicsCount()
		System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.PhysicsTeam> teamComponentDict = this.teamComponentDict

		MagicaCloth.PhysicsTeam item2 = teamComponentDict.Item

		MagicaCloth.ComponentType componentType = item2.GetComponentType()
		ulong local11 = 0

		if (componentType != 0x7D0)

		    if (constant23 > 0)

		        this.ChangeParticleUseUnityPhysics()
		        local11 += 1
		    endif
            
		endif
        

		if (constant27 <= 0)
            goto INSN_181A776A9
        endif
		MagicaCloth.FixedMultiNativeList`1<System.Int32> colliderList = this.colliderList
		 += local11

		System.Int32 item3 = colliderList.Item

		this.ChangeParticleUseUnityPhysics(item3, sw) //(Int32 pindex, Boolean unityPhysics)
		local11 += 1

		INSN_181A776A9:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Void ChangeParticleUseUnityPhysics(System.Int32 pindex, System.Boolean unityPhysics)

		if (constant1 == 0)
		endif
        

		MagicaCloth.PhysicsManagerParticleData particle = base.Particle
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.PhysicsManagerParticleData/ParticleFlag> flagList = particle.flagList

		MagicaCloth.PhysicsManagerParticleData/ParticleFlag item = flagList.Item

		System.Boolean isReadTransform = .IsReadTransform()

		if (isReadTransform == False)
            goto INSN_181A773FA
        endif

		[instruction error - managed method being called is null]

		MagicaCloth.PhysicsManagerParticleData particle2 = base.Particle
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.PhysicsManagerParticleData/ParticleFlag> flagList2 = particle2.flagList

		flagList2.set_Item(pindex, item) //(Int32 index, T value)

		MagicaCloth.PhysicsManagerParticleData particle3 = base.Particle
		MagicaCloth.FixedChunkNativeArray`1<System.Int32> transformIndexList = particle3.transformIndexList

		System.Int32 item2 = transformIndexList.Item
		pindex = item2

		MagicaCloth.PhysicsManagerBoneData bone = base.Bone

		bone.ChangeUnityPhysicsCount(pindex, unityPhysics) //(Int32 boneIndex, Boolean sw)

		INSN_181A773FA:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Void ChangeBoneFlag(System.Int32 teamId, MagicaCloth.PhysicsTeam/TeamCullingMode cullingMode, System.Boolean isCalculation)
		System.Int32 local4 = cullingMode.value__
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = this.teamDataList
		ulong local6 = 0

		T item = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		MagicaCloth.PhysicsManagerBoneData bone = base.Bone
		MagicaCloth.FixedNativeList`1<System.Byte> boneFlagList = bone.boneFlagList
		Unity.Collections.NativeArray`1<T> nativeArray0 = boneFlagList.nativeArray0

		MagicaCloth.PhysicsManagerBoneData bone2 = base.Bone
		MagicaCloth.FixedNativeList`1<System.Byte> boneFlagList2 = bone2.boneFlagList

		Unity.Collections.NativeArray`1<T> nativeArray = .ToJobArray()

		MagicaCloth.UpdateTimeManager updateTime = base.UpdateTime

		if (updateTime.updateMode == 10)

		    System.Boolean isCreated = .IsCreated

		    if (isCreated != False)
		        System.Boolean local22 =  == constant26
		    else
		        ulong local23 = 0
		    endif
            

		    if (local4 != 0)
                goto INSN_181A77208
            endif

		    INSN_181A77208:

		    if (local4 != 10)
                goto INSN_181A77223
            endif

		    if ( >= 4)
                goto INSN_181A7722E
            endif

		    INSN_181A77223:

		    if (local4 != 100)
                goto INSN_181A7722E
            endif
		    ulong local27 = 0

		    INSN_181A7722E:

		    if (constant32 <= 0)
                goto INSN_181A7729A
            endif

		    MagicaCloth.PhysicsManagerParticleData particle = base.Particle
		    MagicaCloth.FixedChunkNativeArray`1<System.Int32> transformIndexList = particle.transformIndexList

		    System.Int32 item2 = transformIndexList.Item
		    item2.m_value = item2

		    if (local27 == 0)
                goto INSN_181A77291
            endif
		    item2.m_value = item2

		    INSN_181A77291:
		    local23 += 1
		     += 1

		    INSN_181A7729A:
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Void EarlyUpdateTeamAlways()
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.PhysicsTeam> teamComponentDict = this.teamComponentDict

		System.Collections.Generic.Dictionary`2/ValueCollection<System.Int32,MagicaCloth.PhysicsTeam> values = teamComponentDict.Values

		System.Collections.Generic.Dictionary`2/ValueCollection/Enumerator<TKey,TValue> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    ulong local10 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(local2, local10) //(Object x, Object y)

		    if (boolean2 != False)

		        System.Boolean isActiveAndEnabled = local2.isActiveAndEnabled

		        if (isActiveAndEnabled != False)

		            if ( != 100)

		                System.Int32 int32 = local2.CompareTo()
		                int32 += 4294966296

		                if (int32 <= 1)

		                    [instruction error - managed method being called is null]
		                endif
                        

		                .Dispose()

		                if (local15 != 0)
                            goto INSN_181A7809F
                        endif
		                return
		                throw new System.NullReferenceException()

		                INSN_181A7809F:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Void PreUpdateTeamAlways()
		ulong local2 = 0
		ulong local3 = 0
		ulong local4 = 0

		UnityEngine.Camera main = UnityEngine.Camera.main
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(main, local7) //(Object x, Object y)

		if (boolean != False)
		    ulong local9 = 0

		    UnityEngine.Camera main2 = UnityEngine.Camera.main
		else
		    MagicaCloth.MagicaPhysicsManager manager = this.manager
		endif
        

		UnityEngine.Transform transform = manager.transform
		this.normalUpdateCount = local3
		System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.PhysicsTeam> teamComponentDict = this.teamComponentDict

		System.Collections.Generic.Dictionary`2/ValueCollection<System.Int32,MagicaCloth.PhysicsTeam> values = teamComponentDict.Values

		System.Collections.Generic.Dictionary`2/ValueCollection/Enumerator<TKey,TValue> enumerator = .GetEnumerator()

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 == False)
            goto INSN_181A78A99
        endif

		if (local2 != 0)
            goto INSN_181A788A8
        endif

		INSN_181A788A8:
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local19 = 0
		ulong local21 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Equality(local2, local21) //(Object x, Object y)

		if (boolean3 != False)
            goto INSN_181A78880
        endif
		  = local2.

		if ( == 0)
            goto INSN_181A78A37
        endif
		  = boolean3.

		System.Boolean boolean4 = UnityEngine.Object.op_Equality()

		UnityEngine.Transform transform2 = local2.transform

		UnityEngine.Vector3 position = .position
		System.Single single = position.z

		UnityEngine.Vector3 position2 = .position
		System.Single single2 = position2.z

		System.Single single3 = UnityEngine.Vector3.Distance()
		  = local2.
		  = single2.
		ulong local37 = 0

		System.Single single4 = UnityEngine.Mathf.Max(single3, local37) //(Single a, Single b)

		System.Single single5 = UnityEngine.Mathf.InverseLerp(single4, single4, single3) //(Single a, Single b, Single value)

		INSN_181A78A37:
		  = local2.
		single2. = single5

		local2.UpdateBlend()
		  = local2.

		if ( == 0)
            goto INSN_181A78880
        endif

		if ( != 0)
            goto INSN_181A78880
        endif
		  = local2.

		if (single2 != 0)
            goto INSN_181A78A87
        endif

		INSN_181A78A87:

		if (single2 != 1.401298464324817E-45)
            goto INSN_181A78880
        endif

		INSN_181A78A99:

		.Dispose()

		if (local42 != 0)
            goto INSN_181A78B29
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_181A78B29:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Int32 CalcMaxUpdateCount(System.Int32 ups, System.Single deltaTime, System.Single physicsDeltaTime, System.Single updateDeltaTime)
		ulong local6 = 0
		ulong local7 = 0
		MagicaCloth.MagicaPhysicsManager manager = this.manager
		MagicaCloth.UpdateTimeManager updateTime = manager.updateTime
		MagicaCloth.UpdateTimeManager/UpdateMode updateMode = updateTime.updateMode

		System.Single globalTimeScale = manager.GetGlobalTimeScale()
		System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.PhysicsTeam> teamComponentDict = this.teamComponentDict

		System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> enumerator = .GetEnumerator()
		System.Collections.Generic.KeyValuePair`2<TKey,TValue> current = enumerator.current

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality()

		    if (boolean2 == False)

		        if (current > 0)
		            MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = this.teamDataList
		              = boolean2.
		              = boolean2.
		              = boolean2.
		              = boolean2.
		              = boolean2.
		              = boolean2.
		              = boolean2.

		            if (updateMode != 1)
                        goto INSN_181A76DD5
                    endif

		            if (constant34 != 0)
                        goto INSN_181A76DD5
                    endif
		            System.Int32 local22 = updateMode.value__

		            INSN_181A76DD5:
		              = boolean2.
		              = boolean2.
		              = boolean2.
		              = boolean2.
		              = boolean2.
		              = boolean2.
		              = boolean2.
		              = local22.
		              = local22.
		              = local22.
		              = local22.
		              = local22.
		              = local22.

		            if (constant34 <= 256)
                        goto INSN_181A76E73
                    endif

		            INSN_181A76E73:

		            if (constant34 == 0)
                        goto INSN_181A76E8A
                    endif
		            deltaTime = physicsDeltaTime

		            INSN_181A76E8A:
		              = boolean2.
		              = boolean2.
		              = boolean2.
		              = boolean2.
		              = boolean2.
		              = boolean2.
		              = boolean2.
		              = boolean2.
		              = boolean2.
		              = boolean2.
		              = boolean2.
		              = boolean2.
		              = boolean2.

		            if (constant34 <= 0x30000)
                        goto INSN_181A76F56
                    endif

		            if (constant34 != 0)
                        goto INSN_181A76F56
                    endif
		            System.Int32 1 = 1

		            System.Int32 int32 = UnityEngine.Mathf.Max(local22, 1) //(Int32 a, Int32 b)

		            INSN_181A76F56:

		            System.Int32 int322 = UnityEngine.Mathf.Max(local7, int32) //(Int32 a, Int32 b)
		        endif
                

		        .Dispose()

		        if (local28 != 0)
                    goto INSN_181A76FE6
                endif
		        System.Int32 4 = 4

		        System.Int32 int323 = UnityEngine.Mathf.Min(local7, 4) //(Int32 a, Int32 b)
		        return int323
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_181A76FE6:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Void PreUpdateTeamData(System.Single deltaTime, System.Single physicsDeltaTime, System.Single updateDeltaTime, System.Int32 ups, System.Int32 maxUpdateCount)
		MagicaCloth.MagicaPhysicsManager manager = this.manager
		MagicaCloth.UpdateTimeManager updateTime = manager.updateTime
		MagicaCloth.UpdateTimeManager/UpdateMode updateMode = updateTime.updateMode

		if (updateMode == 0)
		else
		    System.Boolean local9 = updateMode == 10
		endif
        

		System.Single globalTimeScale = manager.GetGlobalTimeScale()

		if (local9 != False)
            goto INSN_181A78C54
        endif
		deltaTime = updateDeltaTime

		INSN_181A78C54:
		ulong local12 = 0
		ulong local13 = 0

		System.Single timeScale = UnityEngine.Time.timeScale
		ulong local15 = 0

		System.Single time = UnityEngine.Time.time

		MagicaCloth.PhysicsManagerTeamData team = base.Team
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = team.teamDataList

		MagicaCloth.PhysicsManagerTeamData team2 = base.Team
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/WorldInfluence> teamWorldInfluenceList = team2.teamWorldInfluenceList

		MagicaCloth.PhysicsManagerBoneData bone = base.Bone
		MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> bonePosList = bone.bonePosList

		MagicaCloth.PhysicsManagerBoneData bone2 = base.Bone
		MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion> boneRotList = bone2.boneRotList

		MagicaCloth.PhysicsManagerBoneData bone3 = base.Bone
		MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> boneSclList = bone3.boneSclList

		MagicaCloth.PhysicsManagerWindData wind = base.Wind
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerWindData/WindData> windDataList = wind.windDataList

		MagicaCloth.PhysicsManagerWindData wind2 = base.Wind
		System.Collections.Generic.List`1<System.Int32> directionalWindList = wind2.directionalWindList
		System.Int32 _size = directionalWindList._size
		System.Int32 local45 = _size - 1
		ulong local46 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		MagicaCloth.PhysicsManagerCompute compute = base.Compute

		MagicaCloth.PhysicsManagerTeamData team3 = base.Team
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList2 = team3.teamDataList

		MagicaCloth.PhysicsManagerCompute compute2 = base.Compute
		Unity.Jobs.JobHandle jobHandle = compute2.jobHandle

		Unity.Jobs.JobHandle jobHandle2 = Unity.Jobs.IJobParallelForExtensions.Schedule<MagicaCloth.PhysicsManagerTeamData/PreProcessTeamDataJob>()
		compute.jobHandle = constant45
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Void PostUpdateTeamData()

		MagicaCloth.UpdateTimeManager updateTime = base.UpdateTime
		System.Int32 fixedUpdateCount = updateTime.fixedUpdateCount

		MagicaCloth.PhysicsManagerTeamData team = base.Team
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = team.teamDataList
		Unity.Collections.NativeArray`1<T> nativeArray0 = teamDataList.nativeArray0

		MagicaCloth.PhysicsManagerTeamData team2 = base.Team
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/WorldInfluence> teamWorldInfluenceList = team2.teamWorldInfluenceList
		Unity.Collections.NativeArray`1<T> nativeArray02 = teamWorldInfluenceList.nativeArray0

		MagicaCloth.PhysicsManagerCompute compute = base.Compute

		MagicaCloth.PhysicsManagerTeamData team3 = base.Team
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList2 = team3.teamDataList

		MagicaCloth.PhysicsManagerCompute compute2 = base.Compute
		Unity.Jobs.JobHandle jobHandle = compute2.jobHandle

		Unity.Jobs.JobHandle jobHandle2 = Unity.Jobs.IJobParallelForExtensions.Schedule<MagicaCloth.PhysicsManagerTeamData/PostProcessTeamDataJob>()
		compute.jobHandle = constant22
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData
	System.Void .ctor()
		System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.PhysicsTeam> dictionary = new System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.PhysicsTeam>()

		dictionary..ctor()
		this.teamComponentDict = dictionary

		base..ctor()
		return



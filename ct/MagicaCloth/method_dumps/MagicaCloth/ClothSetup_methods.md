Type: ClothSetup


	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothSetup
	System.Void ClothInit(MagicaCloth.PhysicsTeam team, MagicaCloth.MeshData meshData, MagicaCloth.ClothData clothData, MagicaCloth.ClothParams param, System.Func`2<System.Int32,System.UInt32> funcUserFlag)
		MagicaCloth.ClothSetup/<>c__DisplayClass2_0 enumeratorInstance = new MagicaCloth.ClothSetup/<>c__DisplayClass2_0()

		enumeratorInstance..ctor()
		enumeratorInstance.clothData = clothData
		enumeratorInstance.funcUserFlag = clothData
		enumeratorInstance.param = clothData

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerCompute compute = instance.Compute

		MagicaCloth.PhysicsManagerTeamData team = instance.Team

		team.SetMass()

		MagicaCloth.PhysicsManagerTeamData team2 = instance.Team
		System.Int32 teamId = team.teamId

		MagicaCloth.BezierParam gravity = instance.GetGravity()

		team2.SetGravity(teamId, gravity) //(Int32 teamId, BezierParam gravity)

		MagicaCloth.PhysicsManagerTeamData team3 = instance.Team
		System.Int32 teamId2 = team.teamId
		MagicaCloth.PhysicsManagerTeamData team4 = instance.team
		ulong local26 = 0

		[instruction error - managed method being called is null]
		  = team3.

		team3.SetGravityDirection(teamId2, local26) //(Int32 teamId, float3 dir)

		MagicaCloth.PhysicsManagerTeamData team5 = instance.Team
		System.Int32 teamId3 = team.teamId

		MagicaCloth.BezierParam drag = instance.GetDrag()

		team5.SetDrag(teamId3, drag) //(Int32 teamId, BezierParam drag)

		MagicaCloth.PhysicsManagerTeamData team6 = instance.Team
		System.Int32 teamId4 = team.teamId

		MagicaCloth.BezierParam maxVelocity = instance.GetMaxVelocity()

		team6.SetMaxVelocity(teamId4, maxVelocity) //(Int32 teamId, BezierParam maxVelocity)

		MagicaCloth.PhysicsManagerTeamData team7 = instance.Team
		  = instance.
		ulong local42 = 0
		  = instance.

		team7.SetFriction()

		MagicaCloth.PhysicsManagerTeamData team8 = instance.Team
		  = instance.
		  = instance.
		  = instance.

		team8.SetExternalForce()

		MagicaCloth.PhysicsManagerTeamData team9 = instance.Team
		  = instance.
		  = instance.
		System.Boolean useDelay = instance.useDelay
		  = instance.
		  = instance.
		  = instance.
		  = instance.
		  = instance.
		  = instance.

		System.Single clampRotationVelocityLimit = instance.ClampRotationVelocityLimit

		team9.SetWorldInfluence()

		System.Int32 vertexUseCount = team9.VertexUseCount
		System.Boolean local57 = vertexUseCount > 0

		UnityEngine.Debug.Assert(local57) //(Boolean condition)
		  = vertexUseCount.
		System.Boolean local59 =  > 0
		ulong local60 = 0

		UnityEngine.Debug.Assert(local59) //(Boolean condition)
		System.Int32 teamId5 = team.teamId
		  = teamId5.
		  = local59.
		System.Func`2<System.Int32,System.UInt32> func = new System.Func`2<System.Int32,System.UInt32>()

		func..ctor(local60, {'<ClothInit>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`2<System.Int32,System.Single> func2 = new System.Func`2<System.Int32,System.Single>()

		func2..ctor(local60, {'<ClothInit>b__1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`2<System.Int32,Unity.Mathematics.float3> func3 = new System.Func`2<System.Int32,Unity.Mathematics.float3>()

		func3..ctor(local60, {'<ClothInit>b__2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local65 = 0

		MagicaCloth.ChunkData chunkData = func3.CreateParticle()

		MagicaCloth.PhysicsManagerTeamData team10 = func2.Team

		team10.SetParticleChunk()
		  = team10.

		if (func != 0)
		    MagicaCloth.SpringConstraint Spring = compute.<Spring>k__BackingField

		    System.Single springPower = team10.GetSpringPower()

		    System.Int32 int32 = Spring.AddGroup()

		    MagicaCloth.PhysicsManagerTeamData team11 = func2.Team
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = team11.teamDataList

		    System.Int32 item = func2.Item
		    ulong local82 = 0
		      = item.
		    func2. = constant76
		      = item.
		    func2. = 
		      = item.
		    func2. = constant76
		      = item.
		    func2. = 
		      = item.
		    func2. = constant76
		      = item.
		    func2. = 
		      = item.
		    func2. = constant76
		    func2. = 
		      = item.
		    func2. = constant77
		      = item.
		    func2. = 
		      = item.
		    func2. = constant77
		      = item.
		    func2. = 
		      = item.
		      = item.
		    func2. = constant77
		    func2. = 
		    func2. = item

		    MagicaCloth.PhysicsManagerTeamData team12 = func2.Team
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList2 = team12.teamDataList
		    MagicaCloth.MagicaPhysicsManager manager = team12.manager
		    local82.m_value = constant81
		      = team12.
		    local82. = manager
		      = team12.
		    local82. = constant81
		      = team12.
		    local82. = manager
		      = team12.
		    local82. = constant81
		      = team12.
		    local82. = manager
		      = team12.
		    local82. = constant81
		    System.Int32 128 = 128
		endif
        
		  = team10.

		if (func == 0)
            goto INSN_183B0B3DC
        endif
		MagicaCloth.ClampPositionConstraint ClampPosition = compute.<ClampPosition>k__BackingField
		  = team10.

		UnityEngine.Vector3 clampPositionAxisRatio = team10.ClampPositionAxisRatio
		System.Single single = clampPositionAxisRatio.z

		[instruction error - managed method being called is null]
		  = single.

		System.Single clampPositionVelocityInfluence = team10.ClampPositionVelocityInfluence

		System.Int32 int322 = ClampPosition.AddGroup()

		MagicaCloth.PhysicsManagerTeamData team13 = func2.Team
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList3 = team13.teamDataList

		System.Int32 item2 = func2.Item
		ulong local108 = 0
		  = item2.
		func2. = constant93
		  = item2.
		func2. = 
		  = item2.
		func2. = constant93
		  = item2.
		func2. = 
		  = item2.
		func2. = constant93
		  = item2.
		func2. = 
		  = item2.
		func2. = constant93
		func2. = 
		  = item2.
		func2. = constant94
		  = item2.
		func2. = 
		  = item2.
		func2. = constant94
		  = item2.
		func2. = 
		  = item2.
		  = item2.
		func2. = constant94
		func2. = 
		func2. = item2

		MagicaCloth.PhysicsManagerTeamData team14 = func2.Team
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList4 = team14.teamDataList
		MagicaCloth.MagicaPhysicsManager manager2 = team14.manager
		local108.m_value = constant98
		  = team14.
		local108. = manager2
		  = team14.
		local108. = constant98
		  = team14.
		local108. = manager2
		  = team14.
		local108. = constant98
		  = team14.
		local108. = manager2
		  = team14.
		local108. = constant98
		System.Int32 128 = 128
		System.Int32 physicsUpdateCount = team14.physicsUpdateCount

		INSN_183B0B3DC:

		if ( == 0)
            goto INSN_183B0B650
        endif

		System.Int32 clampDistanceConstraintCount = .ClampDistanceConstraintCount

		if (clampDistanceConstraintCount <= 0)
            goto INSN_183B0B650
        endif
		MagicaCloth.ClampDistanceConstraint ClampDistance = compute.<ClampDistance>k__BackingField
		System.Int32 teamId6 = team.teamId
		//UNKNOWN CLASS OFFSET READ HERE

		System.Single clampDistanceMinRatio = .ClampDistanceMinRatio

		System.Single clampDistanceMaxRatio = .ClampDistanceMaxRatio

		System.Single clampDistanceVelocityInfluence = .ClampDistanceVelocityInfluence
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		System.Int32 int323 = ClampDistance.AddGroup()

		MagicaCloth.PhysicsManagerTeamData team15 = func2.Team
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList5 = team15.teamDataList
		System.Int32 teamId7 = team.teamId
		ulong local136 = 0
		MagicaCloth.MagicaPhysicsManager manager3 = team15.manager
		func2. = constant116
		MagicaCloth.FixedNativeList`1<MagicaCloth.CurveParam> teamMassList = team15.teamMassList
		func2. = manager3
		MagicaCloth.FixedNativeList`1<MagicaCloth.CurveParam> teamDragList = team15.teamDragList
		func2. = teamMassList
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/WorldInfluence> teamWorldInfluenceList = team15.teamWorldInfluenceList
		func2. = teamDragList
		System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.PhysicsTeam> teamComponentDict = team15.teamComponentDict
		func2. = teamWorldInfluenceList
		System.Int32 physicsUpdateCount2 = team15.physicsUpdateCount
		func2. = teamComponentDict
		  = team15.
		func2. = physicsUpdateCount2
		func2. = teamComponentDict
		MagicaCloth.MagicaPhysicsManager manager4 = team15.manager
		func2. = constant117
		MagicaCloth.FixedNativeList`1<MagicaCloth.CurveParam> teamMassList2 = team15.teamMassList
		func2. = manager4
		MagicaCloth.FixedNativeList`1<MagicaCloth.CurveParam> teamDragList2 = team15.teamDragList
		func2. = teamMassList2
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/WorldInfluence> teamWorldInfluenceList2 = team15.teamWorldInfluenceList
		func2. = teamDragList2
		System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.PhysicsTeam> teamComponentDict2 = team15.teamComponentDict
		System.Int32 physicsUpdateCount3 = team15.physicsUpdateCount
		func2. = teamWorldInfluenceList2
		func2. = teamComponentDict2
		func2. = physicsUpdateCount3

		MagicaCloth.PhysicsManagerTeamData team16 = func2.Team
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList6 = team16.teamDataList
		MagicaCloth.MagicaPhysicsManager manager5 = team16.manager
		local136.m_value = constant121
		  = team16.
		local136. = manager5
		  = team16.
		local136. = constant121
		  = team16.
		local136. = manager5
		  = team16.
		local136. = constant121
		  = team16.
		local136. = manager5
		  = team16.
		local136. = constant121
		System.Int32 128 = 128
		System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.PhysicsTeam> teamComponentDict3 = team16.teamComponentDict

		INSN_183B0B650:

		System.Int32 structDistanceConstraintCount = .StructDistanceConstraintCount

		System.Int32 bendDistanceConstraintCount = .BendDistanceConstraintCount
		ulong local163 = 0

		System.Int32 nearDistanceConstraintCount = .NearDistanceConstraintCount

		if (nearDistanceConstraintCount <= 0)
            goto INSN_183B0B922
        endif
		MagicaCloth.RestoreDistanceConstraint RestoreDistance = compute.<RestoreDistance>k__BackingField
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		System.Int32 int324 = .AddGroup()
		int323 = int324

		MagicaCloth.PhysicsManagerTeamData team17 = func2.Team
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList7 = team17.teamDataList

		System.Int32 item3 = func2.Item
		ulong local176 = 0
		  = item3.
		func2. = constant145
		  = item3.
		func2. = teamComponentDict3
		  = item3.
		func2. = constant145
		  = item3.
		func2. = teamComponentDict3
		  = item3.
		func2. = constant145
		  = item3.
		func2. = teamComponentDict3
		  = item3.
		func2. = constant145
		func2. = teamComponentDict3
		  = item3.
		func2. = constant146
		  = item3.
		func2. = teamComponentDict3
		  = item3.
		func2. = constant146
		  = item3.
		func2. = teamComponentDict3
		  = item3.
		  = item3.
		func2. = constant146
		func2. = teamComponentDict3
		func2. = item3

		MagicaCloth.PhysicsManagerTeamData team18 = func2.Team
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList8 = team18.teamDataList
		MagicaCloth.MagicaPhysicsManager manager6 = team18.manager
		local176.m_value = constant150
		  = team18.
		local176. = manager6
		  = team18.
		local176. = constant150
		  = team18.
		local176. = manager6
		  = team18.
		local176. = constant150
		  = team18.
		local176. = manager6
		  = team18.
		local176. = constant150
		System.Int32 128 = 128
		System.Int32 physicsUpdateCount4 = team18.physicsUpdateCount

		INSN_183B0B922:

		if ( == 0)
            goto INSN_183B0BB6E
        endif

		System.Int32 restoreRotationConstraintCount = .RestoreRotationConstraintCount

		if (restoreRotationConstraintCount <= 0)
            goto INSN_183B0BB6E
        endif
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		System.Single restoreRotationVelocityInfluence = .RestoreRotationVelocityInfluence
		//UNKNOWN CLASS OFFSET READ HERE

		System.Int32 int325 = int323.AddGroup()
		int323 = int325

		MagicaCloth.PhysicsManagerTeamData team19 = func2.Team
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList9 = team19.teamDataList
		ulong local200 = 0
		MagicaCloth.MagicaPhysicsManager manager7 = team19.manager
		func2. = constant167
		MagicaCloth.FixedNativeList`1<MagicaCloth.CurveParam> teamMassList3 = team19.teamMassList
		func2. = manager7
		MagicaCloth.FixedNativeList`1<MagicaCloth.CurveParam> teamDragList3 = team19.teamDragList
		func2. = teamMassList3
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/WorldInfluence> teamWorldInfluenceList3 = team19.teamWorldInfluenceList
		func2. = teamDragList3
		System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.PhysicsTeam> teamComponentDict4 = team19.teamComponentDict
		func2. = teamWorldInfluenceList3
		System.Int32 physicsUpdateCount5 = team19.physicsUpdateCount
		func2. = teamComponentDict4
		  = team19.
		func2. = physicsUpdateCount5
		func2. = teamComponentDict4
		MagicaCloth.MagicaPhysicsManager manager8 = team19.manager
		func2. = constant168
		MagicaCloth.FixedNativeList`1<MagicaCloth.CurveParam> teamMassList4 = team19.teamMassList
		func2. = manager8
		MagicaCloth.FixedNativeList`1<MagicaCloth.CurveParam> teamDragList4 = team19.teamDragList
		func2. = teamMassList4
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/WorldInfluence> teamWorldInfluenceList4 = team19.teamWorldInfluenceList
		func2. = teamDragList4
		System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.PhysicsTeam> teamComponentDict5 = team19.teamComponentDict
		System.Int32 physicsUpdateCount6 = team19.physicsUpdateCount
		func2. = teamWorldInfluenceList4
		func2. = teamComponentDict5
		func2. = physicsUpdateCount6

		MagicaCloth.PhysicsManagerTeamData team20 = func2.Team
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList10 = team20.teamDataList
		MagicaCloth.MagicaPhysicsManager manager9 = team20.manager
		local200.m_value = constant172
		  = team20.
		local200. = manager9
		  = team20.
		local200. = constant172
		  = team20.
		local200. = manager9
		  = team20.
		local200. = constant172
		  = team20.
		local200. = manager9
		  = team20.
		local200. = constant172
		System.Int32 128 = 128
		System.Int32 physicsUpdateCount7 = team20.physicsUpdateCount

		INSN_183B0BB6E:

		if ( == 0)
            goto INSN_183B0BDBA
        endif

		System.Int32 clampRotationConstraintDataCount = .ClampRotationConstraintDataCount

		if (clampRotationConstraintDataCount <= 0)
            goto INSN_183B0BDBA
        endif
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		System.Single clampRotationVelocityInfluence = .ClampRotationVelocityInfluence

		System.Int32 int326 = int323.AddGroup()
		int323 = int326

		MagicaCloth.PhysicsManagerTeamData team21 = func2.Team
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList11 = team21.teamDataList
		MagicaCloth.MagicaPhysicsManager manager10 = team21.manager
		func2. = constant189
		MagicaCloth.FixedNativeList`1<MagicaCloth.CurveParam> teamMassList5 = team21.teamMassList
		func2. = manager10
		MagicaCloth.FixedNativeList`1<MagicaCloth.CurveParam> teamDragList5 = team21.teamDragList
		func2. = teamMassList5
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/WorldInfluence> teamWorldInfluenceList5 = team21.teamWorldInfluenceList
		func2. = teamDragList5
		System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.PhysicsTeam> teamComponentDict6 = team21.teamComponentDict
		func2. = teamWorldInfluenceList5
		System.Int32 physicsUpdateCount8 = team21.physicsUpdateCount
		func2. = teamComponentDict6
		  = team21.
		func2. = physicsUpdateCount8
		func2. = teamComponentDict6
		MagicaCloth.MagicaPhysicsManager manager11 = team21.manager
		func2. = constant190
		MagicaCloth.FixedNativeList`1<MagicaCloth.CurveParam> teamMassList6 = team21.teamMassList
		func2. = manager11
		MagicaCloth.FixedNativeList`1<MagicaCloth.CurveParam> teamDragList6 = team21.teamDragList
		func2. = teamMassList6
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/WorldInfluence> teamWorldInfluenceList6 = team21.teamWorldInfluenceList
		func2. = teamDragList6
		System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.PhysicsTeam> teamComponentDict7 = team21.teamComponentDict
		System.Int32 physicsUpdateCount9 = team21.physicsUpdateCount
		func2. = teamWorldInfluenceList6
		func2. = teamComponentDict7
		func2. = physicsUpdateCount9



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothSetup
	System.Void ClothDispose(MagicaCloth.PhysicsTeam team)

		System.Boolean isInstance = MagicaCloth.CreateSingleton`1.IsInstance()

		if (isInstance != False)

		    MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerCompute compute = instance.Compute
		    System.Int32 teamId = team.teamId

		    compute.RemoveTeam(teamId) //(Int32 teamId)

		    team.RemoveAllParticle()
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothSetup
	System.Void ClothActive(MagicaCloth.PhysicsTeam team, MagicaCloth.ClothParams param, MagicaCloth.ClothData clothData)

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance
		UnityEngine.Transform influenceTarget = param.influenceTarget

		System.Boolean boolean = UnityEngine.Object.op_Implicit(influenceTarget) //(Object exists)

		if (boolean != False)
		else

		    UnityEngine.Transform transform = team.transform
		endif
        

		MagicaCloth.PhysicsManagerBoneData bone = instance.Bone
		ulong local13 = 0
		ulong local14 = 0
		System.Int32 -1 = 4294967295

		System.Int32 int32 = bone.AddBone(transform, -1, local14) //(Transform target, Int32 pindex, Boolean addParent)
		this.teamBoneIndex = int32

		MagicaCloth.PhysicsManagerTeamData team = instance.Team
		System.Single single = clothData.initScale.z

		team.SetBoneIndex()
		team.influenceTarget = transform
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothSetup
	System.Void ClothInactive(MagicaCloth.PhysicsTeam team)

		System.Boolean isInstance = MagicaCloth.CreateSingleton`1.IsInstance()

		if (isInstance != False)

		    MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerBoneData bone = instance.Bone
		    System.Int32 teamBoneIndex = this.teamBoneIndex
		    System.Int32 -1 = 4294967295

		    System.Boolean boolean = bone.RemoveBone(teamBoneIndex, -1) //(Int32 boneIndex, Int32 pindex)

		    MagicaCloth.PhysicsManagerTeamData team = instance.Team

		    UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		    System.Single single = zero.z

		    team.SetBoneIndex()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothSetup
	System.Void ReplaceBone(MagicaCloth.PhysicsTeam team, MagicaCloth.ClothParams param, System.Collections.Generic.Dictionary`2<UnityEngine.Transform,UnityEngine.Transform> boneReplaceDict)
		UnityEngine.Transform influenceTarget = param.influenceTarget

		System.Boolean boolean = UnityEngine.Object.op_Implicit(influenceTarget) //(Object exists)

		if (boolean != False)
		    throw new System.NullReferenceException()

		    if (local7 != 0)

		        UnityEngine.Transform item = boneReplaceDict.Item
		        param.influenceTarget = item
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothSetup
	System.Void ChangeUseUnityPhysics(System.Boolean sw)

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerBoneData bone = instance.Bone
		System.Int32 teamBoneIndex = this.teamBoneIndex

		bone.ChangeUnityPhysicsCount(teamBoneIndex, sw) //(Int32 boneIndex, Boolean sw)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothSetup
	System.Single get_DistanceBlendRatio()
		System.Single distanceBlendRatio = this.distanceBlendRatio
		return distanceBlendRatio



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothSetup
	System.Void set_DistanceBlendRatio(System.Single value)
		this.distanceBlendRatio = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothSetup
	System.Void ChangeData(MagicaCloth.PhysicsTeam team, MagicaCloth.ClothParams param)
		ulong local3 = 0

		System.Boolean isPlaying = UnityEngine.Application.isPlaying

		if (isPlaying != False)

		    System.Boolean isInstance = MagicaCloth.CreateSingleton`1.IsInstance()

		    if (isInstance != False)
		        ulong local7 = 0

		        System.Boolean boolean = UnityEngine.Object.op_Equality(team, local7) //(Object x, Object y)

		        if (boolean == False)

		            MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		            MagicaCloth.PhysicsManagerCompute compute = instance.Compute
		            ulong local14 = 0

		            System.Boolean boolean2 = param.ChangedParam(local14) //(ParamType ptype)
		            ulong local16 = 0

		            if (boolean2 != False)

		                if (local16 < boolean2)
		                    MagicaCloth.ChunkData particleChunk = team.particleChunk
		                    particleChunk += local16

		                    MagicaCloth.PhysicsManagerParticleData particle = instance.Particle
		                    MagicaCloth.FixedChunkNativeArray`1<System.Single> depthList = particle.depthList
		                    System.Int32 local22 = particleChunk.chunkNo

		                    System.Single item = depthList.Item
		                    ulong local24 = 0

		                    System.Single radius = param.GetRadius(item) //(Single depth)

		                    MagicaCloth.PhysicsManagerParticleData particle2 = instance.Particle
		                    System.Int32 local29 = particleChunk.chunkNo

		                    particle2.SetRadius(local29, local24) //(Int32 index, float3 radius)
		                    local16 += 1
		                endif
                        
		                System.Int32 1 = 1

		                System.Boolean boolean3 = param.ChangedParam(1) //(ParamType ptype)

		                if (boolean3 == False)
                            goto INSN_183B09B85
                        endif

		                MagicaCloth.PhysicsManagerTeamData team = instance.Team
		                MagicaCloth.BezierParam mass = param.mass
		                System.Int32 teamId = team.teamId

		                team.SetMass(teamId, mass) //(Int32 teamId, BezierParam mass)

		                INSN_183B09B85:
		                System.Int32 2 = 2

		                System.Boolean boolean4 = param.ChangedParam(2) //(ParamType ptype)

		                if (boolean4 == False)
                            goto INSN_183B09C35
                        endif

		                MagicaCloth.PhysicsManagerTeamData team2 = instance.Team
		                System.Int32 teamId2 = team.teamId

		                MagicaCloth.BezierParam gravity = param.GetGravity()

		                team2.SetGravity(teamId2, gravity) //(Int32 teamId, BezierParam gravity)

		                MagicaCloth.PhysicsManagerTeamData team3 = instance.Team
		                System.Single single = param.gravityDirection.z
		                ulong local49 = 0
		                System.Int32 teamId3 = team.teamId

		                [instruction error - managed method being called is null]
		                  = team3.

		                team3.SetGravityDirection(teamId3, local49) //(Int32 teamId, float3 dir)

		                INSN_183B09C35:
		                System.Int32 3 = 3

		                System.Boolean boolean5 = param.ChangedParam(3) //(ParamType ptype)

		                if (boolean5 == False)
                            goto INSN_183B09C86
                        endif

		                MagicaCloth.PhysicsManagerTeamData team4 = instance.Team
		                System.Int32 teamId4 = team.teamId

		                MagicaCloth.BezierParam drag = param.GetDrag()

		                team4.SetDrag(teamId4, drag) //(Int32 teamId, BezierParam drag)

		                INSN_183B09C86:
		                System.Int32 4 = 4

		                System.Boolean boolean6 = param.ChangedParam(4) //(ParamType ptype)

		                if (boolean6 == False)
                            goto INSN_183B09CD7
                        endif

		                MagicaCloth.PhysicsManagerTeamData team5 = instance.Team
		                System.Int32 teamId5 = team.teamId

		                MagicaCloth.BezierParam maxVelocity = param.GetMaxVelocity()

		                team5.SetMaxVelocity(teamId5, maxVelocity) //(Int32 teamId, BezierParam maxVelocity)

		                INSN_183B09CD7:
		                System.Int32 19 = 19

		                System.Boolean boolean7 = param.ChangedParam(19) //(ParamType ptype)

		                if (boolean7 == False)
                            goto INSN_183B09D2E
                        endif

		                MagicaCloth.PhysicsManagerTeamData team6 = instance.Team
		                System.Single windRandomScale = param.windRandomScale
		                System.Single windInfluence = param.windInfluence
		                System.Single massInfluence = param.massInfluence
		                System.Int32 teamId6 = team.teamId

		                team6.SetExternalForce(teamId6, massInfluence, windInfluence, windRandomScale) //(Int32 teamId, Single massInfluence, Single windInfluence, Single windRandomScale)

		                INSN_183B09D2E:
		                System.Int32 16 = 16

		                System.Boolean boolean8 = param.ChangedParam(16) //(ParamType ptype)

		                if (boolean8 == False)
                            goto INSN_183B09D7D
                        endif

		                MagicaCloth.PhysicsManagerTeamData team7 = instance.Team
		                System.Single staticFriction = param.staticFriction
		                System.Single friction = param.friction
		                System.Int32 teamId7 = team.teamId

		                team7.SetFriction(teamId7, friction, staticFriction) //(Int32 teamId, Single dynamicFriction, Single staticFriction)

		                INSN_183B09D7D:
		                System.Int32 5 = 5

		                System.Boolean boolean9 = param.ChangedParam(5) //(ParamType ptype)

		                if (boolean9 == False)
                            goto INSN_183B09E6E
                        endif

		                MagicaCloth.PhysicsManagerTeamData team8 = instance.Team
		                System.Single maxRotationSpeed = param.maxRotationSpeed
		                MagicaCloth.BezierParam worldMoveInfluence = param.worldMoveInfluence
		                System.Single teleportDistance = param.teleportDistance
		                System.Single teleportRotation = param.teleportRotation
		                System.Single resetStabilizationTime = param.resetStabilizationTime
		                MagicaCloth.BezierParam clampRotationAngle = param.clampRotationAngle

		                System.Single clampRotationVelocityLimit = param.ClampRotationVelocityLimit
		                staticFriction = maxRotationSpeed
		                friction = local90

		                team8.SetWorldInfluence()
		                ulong local101 = 0

		                INSN_183B09E6E:
		                System.Int32 9 = 9

		                System.Boolean boolean10 = param.ChangedParam(9) //(ParamType ptype)

		                if (team8 == 0)
                            goto INSN_183B09EF5
                        endif
		                MagicaCloth.RestoreDistanceConstraint RestoreDistance = compute.<RestoreDistance>k__BackingField
		                MagicaCloth.BezierParam nearDistanceStiffness = param.nearDistanceStiffness
		                System.Single restoreDistanceVelocityInfluence = param.restoreDistanceVelocityInfluence
		                MagicaCloth.BezierParam mass2 = param.mass
		                System.Int32 teamId8 = team.teamId
		                System.Boolean useNearDistance = param.useNearDistance
		                MagicaCloth.BezierParam bendDistanceStiffness = param.bendDistanceStiffness
		                System.Boolean useBendDistance = param.useBendDistance
		                MagicaCloth.BezierParam structDistanceStiffness = param.structDistanceStiffness

		                RestoreDistance.ChangeParam(teamId8, mass2, restoreDistanceVelocityInfluence, structDistanceStiffness, useBendDistance, bendDistanceStiffness, useNearDistance, nearDistanceStiffness) //(Int32 teamId, BezierParam mass, Single velocityInfluence, BezierParam structStiffness, Boolean useBend, BezierParam bendStiffness, Boolean useNear, BezierParam nearStiffness)

		                INSN_183B09EF5:
		                System.Int32 14 = 14

		                System.Boolean boolean11 = param.ChangedParam(14) //(ParamType ptype)

		                if (boolean11 == False)
                            goto INSN_183B09F43
                        endif
		                MagicaCloth.TriangleBendConstraint TriangleBend = compute.<TriangleBend>k__BackingField
		                MagicaCloth.BezierParam triangleBend = param.triangleBend
		                System.Boolean useTriangleBend = param.useTriangleBend
		                System.Int32 teamId9 = team.teamId

		                TriangleBend.ChangeParam(teamId9, useTriangleBend, triangleBend) //(Int32 teamId, Boolean active, BezierParam stiffness)

		                INSN_183B09F43:
		                System.Int32 6 = 6

		                System.Boolean boolean12 = param.ChangedParam(6) //(ParamType ptype)

		                if (boolean12 == False)
                            goto INSN_183B09FCC
                        endif
		                MagicaCloth.ClampDistanceConstraint ClampDistance = compute.<ClampDistance>k__BackingField
		                System.Int32 teamId10 = team.teamId
		                System.Boolean useClampDistanceRatio = param.useClampDistanceRatio

		                System.Single clampDistanceMinRatio = param.ClampDistanceMinRatio
		                local90 = clampDistanceMinRatio

		                System.Single clampDistanceMaxRatio = param.ClampDistanceMaxRatio
		                maxRotationSpeed = clampDistanceMaxRatio

		                System.Single clampDistanceVelocityInfluence = param.ClampDistanceVelocityInfluence
		                restoreDistanceVelocityInfluence = local90

		                ClampDistance.ChangeParam(teamId10, useClampDistanceRatio, restoreDistanceVelocityInfluence, maxRotationSpeed, clampDistanceVelocityInfluence) //(Int32 teamId, Boolean active, Single minRatio, Single maxRatio, Single velocityInfluence)

		                INSN_183B09FCC:
		                System.Int32 7 = 7

		                System.Boolean boolean13 = param.ChangedParam(7) //(ParamType ptype)

		                if (boolean13 == False)
                            goto INSN_183B0A091
                        endif
		                MagicaCloth.ClampPositionConstraint ClampPosition = compute.<ClampPosition>k__BackingField

		                UnityEngine.Vector3 clampPositionAxisRatio = param.ClampPositionAxisRatio
		                System.Single single2 = clampPositionAxisRatio.z

		                [instruction error - managed method being called is null]
		                  = single2.

		                System.Single clampPositionVelocityInfluence = param.ClampPositionVelocityInfluence

		                ClampPosition.ChangeParam()

		                INSN_183B0A091:
		                System.Int32 10 = 10

		                System.Boolean boolean14 = param.ChangedParam(10) //(ParamType ptype)

		                if (boolean14 == False)
                            goto INSN_183B0A106
                        endif
		                MagicaCloth.RestoreRotationConstraint RestoreRotation = compute.<RestoreRotation>k__BackingField
		                System.Int32 teamId11 = team.teamId
		                System.Boolean useRestoreRotation = param.useRestoreRotation

		                System.Single restoreRotationVelocityInfluence = param.RestoreRotationVelocityInfluence

		                RestoreRotation.ChangeParam(teamId11, useRestoreRotation, triangleBend, restoreRotationVelocityInfluence) //(Int32 teamId, Boolean active, BezierParam power, Single velocityInfluence)

		                INSN_183B0A106:
		                System.Int32 8 = 8

		                System.Boolean boolean15 = param.ChangedParam(8) //(ParamType ptype)

		                if (boolean15 == False)
                            goto INSN_183B0A1C4
                        endif
		                MagicaCloth.ClampRotationConstraint ClampRotation = compute.<ClampRotation>k__BackingField
		                System.Int32 teamId12 = team.teamId
		                System.Boolean useClampRotation = param.useClampRotation

		                System.Single clampRotationVelocityInfluence = param.ClampRotationVelocityInfluence

		                ClampRotation.ChangeParam(teamId12, useClampRotation, triangleBend, clampRotationVelocityInfluence) //(Int32 teamId, Boolean active, BezierParam maxAngle, Single velocityInfluence)

		                MagicaCloth.PhysicsManagerTeamData team9 = instance.Team
		                System.Int32 teamId13 = team.teamId
		                MagicaCloth.BezierParam clampRotationAngle2 = param.clampRotationAngle

		                System.Single clampRotationVelocityLimit2 = param.ClampRotationVelocityLimit
		                restoreDistanceVelocityInfluence = clampRotationVelocityLimit2

		                team9.SetClampRotation(teamId13, clampRotationAngle2, restoreDistanceVelocityInfluence) //(Int32 teamId, BezierParam clampRotation, Single velocityLimit)

		                INSN_183B0A1C4:
		                System.Int32 12 = 12

		                System.Boolean boolean16 = param.ChangedParam(12) //(ParamType ptype)

		                if (boolean16 == False)
                            goto INSN_183B0A268
                        endif
		                MagicaCloth.AdjustRotationWorker AdjustRotationWorker = compute.<AdjustRotationWorker>k__BackingField
		                MagicaCloth.ClothParams/AdjustMode adjustMode = param.adjustMode

		                UnityEngine.Vector3 adjustRotationVector = param.AdjustRotationVector
		                System.Single single3 = adjustRotationVector.z

		                [instruction error - managed method being called is null]
		                System.Int32 local178 = adjustMode.value__
		                  = single3.

		                AdjustRotationWorker.ChangeParam()

		                INSN_183B0A268:
		                System.Int32 16 = 16

		                System.Boolean boolean17 = param.ChangedParam(16) //(ParamType ptype)

		                if (boolean17 == False)
                            goto INSN_183B0A2E1
                        endif
		                MagicaCloth.ColliderCollisionConstraint Collision = compute.<Collision>k__BackingField
		                System.Int32 teamId14 = team.teamId
		                System.Boolean useCollision = param.useCollision
		                MagicaCloth.MagicaPhysicsManager Manager = Collision.<Manager>k__BackingField

		                MagicaCloth.PhysicsManagerTeamData team10 = Manager.Team
		                System.Int64 local190 = 32

		                team10.SetFlag(teamId14, local190, useCollision) //(Int32 teamId, UInt32 flag, Boolean sw)

		                INSN_183B0A2E1:
		                System.Int32 11 = 11

		                System.Boolean boolean18 = param.ChangedParam(11) //(ParamType ptype)

		                if (boolean18 == False)
                            goto INSN_183B0A344
                        endif
		                MagicaCloth.SpringConstraint Spring = compute.<Spring>k__BackingField
		                System.Int32 teamId15 = team.teamId
		                System.Boolean useSpring = param.useSpring

		                System.Single springPower = param.GetSpringPower()
		                restoreDistanceVelocityInfluence = springPower

		                Spring.ChangeParam(teamId15, useSpring, restoreDistanceVelocityInfluence) //(Int32 teamId, Boolean active, Single spring)

		                INSN_183B0A344:
		                System.Int32 17 = 17

		                System.Boolean boolean19 = param.ChangedParam(17) //(ParamType ptype)

		                if (boolean19 == False)
                            goto INSN_183B0A544
                        endif
		                MagicaCloth.LineWorker LineWorker = compute.<LineWorker>k__BackingField
		                System.Int32 teamId16 = team.teamId
		                System.Boolean useLineAvarageRotation = param.useLineAvarageRotation

		                MagicaCloth.MagicaPhysicsManager instance2 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		                MagicaCloth.PhysicsManagerTeamData team11 = instance2.Team
		                MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = team11.teamDataList

		                MagicaCloth.MagicaPhysicsManager item2 = instance2.Item
		                System.IntPtr m_CachedPtr = item2.m_CachedPtr
		                instance2. = constant118
		                MagicaCloth.PhysicsManagerParticleData particle3 = item2.particle
		                instance2. = m_CachedPtr
		                MagicaCloth.PhysicsManagerMeshData mesh = item2.mesh
		                instance2. = particle3
		                MagicaCloth.PhysicsManagerWindData wind = item2.wind
		                instance2. = mesh
		                MagicaCloth.PhysicsManagerCompute compute2 = item2.compute
		                instance2. = wind
		                MagicaCloth.PhysicsManagerPostUpdateEvent onPostUpdate = item2.OnPostUpdate
		                instance2. = compute2
		                instance2. = onPostUpdate
		                  = item2.
		                instance2. = onPostUpdate
		                System.IntPtr m_CachedPtr2 = item2.m_CachedPtr
		                instance2. = constant119
		                MagicaCloth.PhysicsManagerParticleData particle4 = item2.particle
		                instance2.m_CachedPtr = m_CachedPtr2
		                MagicaCloth.PhysicsManagerMeshData mesh2 = item2.mesh
		                instance2.particle = particle4
		                MagicaCloth.PhysicsManagerWindData wind2 = item2.wind
		                instance2.mesh = mesh2
		                MagicaCloth.PhysicsManagerCompute compute3 = item2.compute
		                MagicaCloth.PhysicsManagerPostUpdateEvent onPostUpdate2 = item2.OnPostUpdate
		                instance2.wind = wind2
		                instance2.compute = compute3
		                instance2.OnPostUpdate = onPostUpdate2
		                MagicaCloth.FixedNativeList`1<MagicaCloth.LineWorker/GroupData> groupList = LineWorker.groupList

		                MagicaCloth.MagicaPhysicsManager item3 = instance2.Item
		                MagicaCloth.FixedNativeList`1<MagicaCloth.LineWorker/GroupData> groupList2 = LineWorker.groupList
		                System.Boolean local226 = useLineAvarageRotation != False

		                groupList2.set_Item()

		                MagicaCloth.PhysicsManagerTeamData team12 = instance.Team
		                System.Boolean useFixedNonRotation = param.useFixedNonRotation
		                System.Int64 local230 = 4
		                System.Int32 teamId17 = team.teamId

		                team12.SetFlag(teamId17, local230, useFixedNonRotation) //(Int32 teamId, UInt32 flag, Boolean sw)

		                INSN_183B0A544:
		                System.Int32 20 = 20

		                System.Boolean boolean20 = param.ChangedParam(20) //(ParamType ptype)

		                if (boolean20 == False)
                            goto INSN_183B0A5A2
                        endif
		                MagicaCloth.PenetrationConstraint Penetration = compute.<Penetration>k__BackingField
		                MagicaCloth.BezierParam penetrationRadius = param.penetrationRadius
		                MagicaCloth.BezierParam penetrationDistance = param.penetrationDistance
		                System.Boolean usePenetration = param.usePenetration
		                System.Int32 teamId18 = team.teamId

		                Penetration.ChangeParam(teamId18, usePenetration, penetrationDistance, penetrationRadius) //(Int32 teamId, Boolean active, BezierParam distance, BezierParam radius)

		                INSN_183B0A5A2:

		                param.ClearChangeParam()
		            endif
                    
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothSetup
	System.Void .ctor()
		this.teamBoneIndex = 4294967295
		this.distanceBlendRatio = 1

		base..ctor()
		return



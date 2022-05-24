Type: PhysicsManagerParticleData


	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerParticleData
	System.Void Create()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.PhysicsManagerParticleData/ParticleFlag> fixedChunkNativeArray = new MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.PhysicsManagerParticleData/ParticleFlag>()

		fixedChunkNativeArray..ctor()
		this.flagList = fixedChunkNativeArray
		MagicaCloth.FixedChunkNativeArray`1<System.Int32> fixedChunkNativeArray2 = new MagicaCloth.FixedChunkNativeArray`1<System.Int32>()

		fixedChunkNativeArray2..ctor()
		this.teamIdList = fixedChunkNativeArray2
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> fixedChunkNativeArray3 = new MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3>()

		fixedChunkNativeArray3..ctor()
		this.posList = fixedChunkNativeArray3
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> fixedChunkNativeArray4 = new MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion>()

		fixedChunkNativeArray4..ctor()
		this.rotList = fixedChunkNativeArray4
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> fixedChunkNativeArray5 = new MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3>()

		fixedChunkNativeArray5..ctor()
		this.oldPosList = fixedChunkNativeArray5
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> fixedChunkNativeArray6 = new MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion>()

		fixedChunkNativeArray6..ctor()
		this.oldRotList = fixedChunkNativeArray6
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> fixedChunkNativeArray7 = new MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3>()

		fixedChunkNativeArray7..ctor()
		this.oldSlowPosList = fixedChunkNativeArray7
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> fixedChunkNativeArray8 = new MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3>()

		fixedChunkNativeArray8..ctor()
		this.localPosList = fixedChunkNativeArray8
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> fixedChunkNativeArray9 = new MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3>()

		fixedChunkNativeArray9..ctor()
		this.basePosList = fixedChunkNativeArray9
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> fixedChunkNativeArray10 = new MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion>()

		fixedChunkNativeArray10..ctor()
		this.baseRotList = fixedChunkNativeArray10
		MagicaCloth.FixedChunkNativeArray`1<System.Single> fixedChunkNativeArray11 = new MagicaCloth.FixedChunkNativeArray`1<System.Single>()

		fixedChunkNativeArray11..ctor()
		this.depthList = fixedChunkNativeArray11
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> fixedChunkNativeArray12 = new MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3>()

		fixedChunkNativeArray12..ctor()
		this.radiusList = fixedChunkNativeArray12
		MagicaCloth.FixedChunkNativeArray`1<System.Int32> fixedChunkNativeArray13 = new MagicaCloth.FixedChunkNativeArray`1<System.Int32>()

		fixedChunkNativeArray13..ctor()
		this.restoreTransformIndexList = fixedChunkNativeArray13
		MagicaCloth.FixedChunkNativeArray`1<System.Int32> fixedChunkNativeArray14 = new MagicaCloth.FixedChunkNativeArray`1<System.Int32>()

		fixedChunkNativeArray14..ctor()
		this.transformIndexList = fixedChunkNativeArray14
		MagicaCloth.FixedChunkNativeArray`1<System.Single> fixedChunkNativeArray15 = new MagicaCloth.FixedChunkNativeArray`1<System.Single>()

		fixedChunkNativeArray15..ctor()
		this.frictionList = fixedChunkNativeArray15
		MagicaCloth.FixedChunkNativeArray`1<System.Single> fixedChunkNativeArray16 = new MagicaCloth.FixedChunkNativeArray`1<System.Single>()

		fixedChunkNativeArray16..ctor()
		this.staticFrictionList = fixedChunkNativeArray16
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> fixedChunkNativeArray17 = new MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3>()

		fixedChunkNativeArray17..ctor()
		this.velocityList = fixedChunkNativeArray17
		MagicaCloth.FixedChunkNativeArray`1<System.Int32> fixedChunkNativeArray18 = new MagicaCloth.FixedChunkNativeArray`1<System.Int32>()

		fixedChunkNativeArray18..ctor()
		this.collisionLinkIdList = fixedChunkNativeArray18
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> fixedChunkNativeArray19 = new MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3>()

		fixedChunkNativeArray19..ctor()
		this.collisionNormalList = fixedChunkNativeArray19
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> fixedChunkNativeArray20 = new MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3>()

		fixedChunkNativeArray20..ctor()
		this.nextPos0List = fixedChunkNativeArray20
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> fixedChunkNativeArray21 = new MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3>()

		fixedChunkNativeArray21..ctor()
		this.nextPos1List = fixedChunkNativeArray21
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> fixedChunkNativeArray22 = new MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion>()

		fixedChunkNativeArray22..ctor()
		this.nextRot0List = fixedChunkNativeArray22
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> fixedChunkNativeArray23 = new MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion>()

		fixedChunkNativeArray23..ctor()
		this.nextRot1List = fixedChunkNativeArray23
		ulong local24 = 0
		ulong local28 = 0
		System.Int32 2 = 2
		Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity

		MagicaCloth.ChunkData chunkData = .CreateParticle()

		this.SetEnable()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerParticleData
	System.Void Dispose()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.PhysicsManagerParticleData/ParticleFlag> flagList = this.flagList

		if (flagList != 0)

		    flagList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<System.Int32> teamIdList = this.teamIdList

		    teamIdList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> posList = this.posList

		    posList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> rotList = this.rotList

		    rotList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> oldPosList = this.oldPosList

		    oldPosList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> oldRotList = this.oldRotList

		    oldRotList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> oldSlowPosList = this.oldSlowPosList

		    oldSlowPosList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> localPosList = this.localPosList

		    localPosList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> basePosList = this.basePosList

		    basePosList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> baseRotList = this.baseRotList

		    baseRotList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<System.Single> depthList = this.depthList

		    depthList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> radiusList = this.radiusList

		    radiusList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<System.Int32> restoreTransformIndexList = this.restoreTransformIndexList

		    restoreTransformIndexList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<System.Int32> transformIndexList = this.transformIndexList

		    transformIndexList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<System.Single> frictionList = this.frictionList

		    frictionList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<System.Single> staticFrictionList = this.staticFrictionList

		    staticFrictionList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> velocityList = this.velocityList

		    velocityList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<System.Int32> collisionLinkIdList = this.collisionLinkIdList

		    collisionLinkIdList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> collisionNormalList = this.collisionNormalList

		    collisionNormalList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> nextPos0List = this.nextPos0List

		    nextPos0List.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> nextPos1List = this.nextPos1List

		    nextPos1List.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> nextRot0List = this.nextRot0List

		    nextRot0List.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> nextRot1List = this.nextRot1List

		    nextRot1List.Dispose()
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerParticleData
	MagicaCloth.ChunkData CreateParticle(System.UInt32 flag, System.Int32 team, Unity.Mathematics.float3 wpos, Unity.Mathematics.quaternion wrot, System.Single depth, Unity.Mathematics.float3 radius, Unity.Mathematics.float3 targetLocalPos)
		System.Single local8 = wpos.x
		ulong local9 = 0
		this. = local9
		System.Int32 1 = 1
		this. = local9
		System.UInt32[] local10 = new System.UInt32[0]
		local10[0] = team

		..ctor(local10) //(UInt32[] flags)
		  = flag.

		MagicaCloth.ChunkData chunkData = .Add(local10) //(T data)
		  = flag.

		MagicaCloth.ChunkData chunkData2 = .Add(local10) //(T data)
		  = flag.
		  = team.

		MagicaCloth.ChunkData chunkData3 = .Add(local10) //(T data)
		  = flag.

		MagicaCloth.ChunkData chunkData4 = .Add(local10) //(T data)
		  = flag.
		  = team.

		MagicaCloth.ChunkData chunkData5 = .Add(local10) //(T data)
		  = flag.

		MagicaCloth.ChunkData chunkData6 = .Add(local10) //(T data)
		  = flag.
		  = team.

		MagicaCloth.ChunkData chunkData7 = .Add(local10) //(T data)
		  = flag.

		MagicaCloth.ChunkData chunkData8 = .Add(local10) //(T data)
		  = flag.
		  = team.

		MagicaCloth.ChunkData chunkData9 = .Add(local10) //(T data)
		  = flag.

		MagicaCloth.ChunkData chunkData10 = .Add(local10) //(T data)
		  = flag.

		MagicaCloth.ChunkData chunkData11 = .Add(local10) //(T data)
		  = flag.

		MagicaCloth.ChunkData chunkData12 = .Add(local10) //(T data)
		  = flag.

		MagicaCloth.ChunkData chunkData13 = .Add(local10) //(T data)
		  = flag.

		MagicaCloth.ChunkData chunkData14 = .Add(local10) //(T data)
		  = flag.

		MagicaCloth.ChunkData chunkData15 = .Add(local10) //(T data)
		  = flag.

		MagicaCloth.ChunkData chunkData16 = .Add(local10) //(T data)
		  = flag.

		MagicaCloth.ChunkData chunkData17 = .Add(local10) //(T data)
		  = flag.

		MagicaCloth.ChunkData chunkData18 = .Add(local10) //(T data)
		  = flag.

		MagicaCloth.ChunkData chunkData19 = .Add(local10) //(T data)
		  = flag.
		Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity

		MagicaCloth.ChunkData chunkData20 = .Add(team) //(T data)
		  = flag.
		Unity.Mathematics.quaternion identity2 = Unity.Mathematics.quaternion.identity

		MagicaCloth.ChunkData chunkData21 = .Add(team) //(T data)
		  = flag.

		MagicaCloth.ChunkData chunkData22 = .Add(team) //(T data)
		  = flag.

		MagicaCloth.ChunkData chunkData23 = .Add(team) //(T data)

		System.Boolean isCollider = .IsCollider()
		this. = constant16

		if (isCollider != False)
		endif
        
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerParticleData
	MagicaCloth.ChunkData CreateParticle(System.Int32 team, System.Int32 count, System.Func`2<System.Int32,System.UInt32> funcFlag, System.Func`2<System.Int32,Unity.Mathematics.float3> funcWpos, System.Func`2<System.Int32,Unity.Mathematics.quaternion> funcWrot, System.Func`2<System.Int32,System.Single> funcDepth, System.Func`2<System.Int32,Unity.Mathematics.float3> funcRadius, System.Func`2<System.Int32,Unity.Mathematics.float3> funcTargetLocalPos)
		  = team.
		ulong local9 = 0

		MagicaCloth.ChunkData chunkData = .AddChunk(team) //(Int32 length)
		  = team.

		MagicaCloth.ChunkData chunkData2 = .AddChunk(team) //(Int32 length)
		  = team.

		MagicaCloth.ChunkData chunkData3 = .AddChunk(team) //(Int32 length)
		  = team.

		MagicaCloth.ChunkData chunkData4 = .AddChunk(team) //(Int32 length)
		  = team.

		MagicaCloth.ChunkData chunkData5 = .AddChunk(team) //(Int32 length)
		  = team.

		MagicaCloth.ChunkData chunkData6 = .AddChunk(team) //(Int32 length)
		  = team.

		MagicaCloth.ChunkData chunkData7 = .AddChunk(team) //(Int32 length)
		  = team.

		MagicaCloth.ChunkData chunkData8 = .AddChunk(team) //(Int32 length)
		  = team.

		MagicaCloth.ChunkData chunkData9 = .AddChunk(team) //(Int32 length)
		  = team.

		MagicaCloth.ChunkData chunkData10 = .AddChunk(team) //(Int32 length)
		  = team.

		MagicaCloth.ChunkData chunkData11 = .AddChunk(team) //(Int32 length)
		  = team.

		MagicaCloth.ChunkData chunkData12 = .AddChunk(team) //(Int32 length)
		  = team.

		MagicaCloth.ChunkData chunkData13 = .AddChunk(team) //(Int32 length)
		  = team.

		MagicaCloth.ChunkData chunkData14 = .AddChunk(team) //(Int32 length)
		  = team.

		MagicaCloth.ChunkData chunkData15 = .AddChunk(team) //(Int32 length)
		  = team.

		MagicaCloth.ChunkData chunkData16 = .AddChunk(team) //(Int32 length)
		  = team.

		MagicaCloth.ChunkData chunkData17 = .AddChunk(team) //(Int32 length)
		  = team.

		MagicaCloth.ChunkData chunkData18 = .AddChunk(team) //(Int32 length)
		  = team.

		MagicaCloth.ChunkData chunkData19 = .AddChunk(team) //(Int32 length)
		  = team.

		MagicaCloth.ChunkData chunkData20 = .AddChunk(team) //(Int32 length)
		  = team.

		MagicaCloth.ChunkData chunkData21 = .AddChunk(team) //(Int32 length)
		  = team.

		MagicaCloth.ChunkData chunkData22 = .AddChunk(team) //(Int32 length)
		  = team.

		MagicaCloth.ChunkData chunkData23 = .AddChunk(team) //(Int32 length)
		  = team.

		.Fill()
		  = team.
		Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity

		count.Fill()
		  = team.
		Unity.Mathematics.quaternion identity2 = Unity.Mathematics.quaternion.identity

		count.Fill()

		if (funcFlag > 0)
		    Unity.Mathematics.quaternion identity3 = Unity.Mathematics.quaternion.identity

		    if (quaternion != 0)

		        System.UInt32 uInt32 = .Invoke(local9) //(T arg)
		    endif
            
		    System.UInt32[] local42 = new System.UInt32[1]
		    local42[0] = 1

		    ..ctor(local42) //(UInt32[] flags)

		    if (local42 == 0)
                goto INSN_181C07BE4
            endif

		    TResult tResult = .Invoke(local42) //(T arg)
		      = .

		    INSN_181C07BE4:

		    if (tResult == 0)
                goto INSN_181C07C09
            endif

		    TResult tResult2 = .Invoke(tResult) //(T arg)

		    INSN_181C07C09:

		    if (tResult2 == 0)
                goto INSN_181C07C35
            endif

		    TResult tResult3 = .Invoke(tResult2) //(T arg)
		      = .

		    INSN_181C07C35:

		    if (tResult3 == 0)
                goto INSN_181C07C57
            endif

		    System.Single single = tResult3.Invoke(local9) //(T arg)

		    INSN_181C07C57:

		    if (tResult3 == 0)
                goto INSN_181C07C85
            endif

		    TResult tResult4 = .Invoke(tResult3) //(T arg)
		      = .

		    INSN_181C07C85:
		      = team.

		    .set_Item(count, local9) //(Int32 index, T value)
		      = team.

		    .set_Item()
		      = team.

		    .set_Item()
		      = team.

		    .set_Item()
		      = team.

		    .set_Item()
		      = team.

		    .set_Item()
		      = team.

		    .set_Item()
		      = team.

		    .set_Item()
		      = team.

		    .set_Item()
		      = team.

		    .set_Item()
		      = team.

		    .set_Item()
		      = team.

		    .set_Item()
		      = team.

		    .set_Item()

		    System.Boolean isCollider = .IsCollider()

		    if (isCollider == False)
                goto INSN_181C07E94
            endif

		    INSN_181C07E94:
		    local9 += 1
		endif
        
		this. = constant25
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerParticleData
	System.Void RemoveParticle(MagicaCloth.ChunkData c)
		ulong local2 = 0

		if ( > 0)
		    MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.PhysicsManagerParticleData/ParticleFlag> flagList = this.flagList
		    c += local2

		    MagicaCloth.PhysicsManagerParticleData/ParticleFlag item = flagList.Item

		    System.Boolean isCollider = flagList.IsCollider()

		    if (isCollider != False)
		    endif
            
		    local2 += 1
		endif
        
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.PhysicsManagerParticleData/ParticleFlag> flagList2 = this.flagList

		flagList2.RemoveChunk(c) //(ChunkData chunk)
		MagicaCloth.FixedChunkNativeArray`1<System.Int32> teamIdList = this.teamIdList

		teamIdList.RemoveChunk(c) //(ChunkData chunk)
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> posList = this.posList

		posList.RemoveChunk(c) //(ChunkData chunk)
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> rotList = this.rotList

		rotList.RemoveChunk(c) //(ChunkData chunk)
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> oldPosList = this.oldPosList

		oldPosList.RemoveChunk(c) //(ChunkData chunk)
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> oldRotList = this.oldRotList

		oldRotList.RemoveChunk(c) //(ChunkData chunk)
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> oldSlowPosList = this.oldSlowPosList

		oldSlowPosList.RemoveChunk(c) //(ChunkData chunk)
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> localPosList = this.localPosList

		localPosList.RemoveChunk(c) //(ChunkData chunk)
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> basePosList = this.basePosList

		basePosList.RemoveChunk(c) //(ChunkData chunk)
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> baseRotList = this.baseRotList

		baseRotList.RemoveChunk(c) //(ChunkData chunk)
		MagicaCloth.FixedChunkNativeArray`1<System.Single> depthList = this.depthList

		depthList.RemoveChunk(c) //(ChunkData chunk)
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> radiusList = this.radiusList

		radiusList.RemoveChunk(c) //(ChunkData chunk)
		MagicaCloth.FixedChunkNativeArray`1<System.Single> frictionList = this.frictionList

		frictionList.RemoveChunk(c) //(ChunkData chunk)
		MagicaCloth.FixedChunkNativeArray`1<System.Single> staticFrictionList = this.staticFrictionList

		staticFrictionList.RemoveChunk(c) //(ChunkData chunk)
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> velocityList = this.velocityList

		velocityList.RemoveChunk(c) //(ChunkData chunk)
		MagicaCloth.FixedChunkNativeArray`1<System.Int32> collisionLinkIdList = this.collisionLinkIdList

		collisionLinkIdList.RemoveChunk(c) //(ChunkData chunk)
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> collisionNormalList = this.collisionNormalList

		collisionNormalList.RemoveChunk(c) //(ChunkData chunk)
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> nextPos0List = this.nextPos0List

		nextPos0List.RemoveChunk(c) //(ChunkData chunk)
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> nextPos1List = this.nextPos1List

		nextPos1List.RemoveChunk(c) //(ChunkData chunk)
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> nextRot0List = this.nextRot0List

		nextRot0List.RemoveChunk(c) //(ChunkData chunk)
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> nextRot1List = this.nextRot1List

		nextRot1List.RemoveChunk(c) //(ChunkData chunk)
		MagicaCloth.FixedChunkNativeArray`1<System.Int32> restoreTransformIndexList = this.restoreTransformIndexList

		restoreTransformIndexList.RemoveChunk(c) //(ChunkData chunk)
		MagicaCloth.FixedChunkNativeArray`1<System.Int32> transformIndexList = this.transformIndexList

		transformIndexList.RemoveChunk(c) //(ChunkData chunk)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerParticleData
	System.Void SetEnable(MagicaCloth.ChunkData c, System.Boolean sw, System.Func`2<System.Int32,UnityEngine.Transform> funcTarget, System.Func`2<System.Int32,Unity.Mathematics.float3> funcLpos, System.Func`2<System.Int32,Unity.Mathematics.quaternion> funcLrot)
		ulong local6 = 0

		if (quaternion > 0)
		    MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.PhysicsManagerParticleData/ParticleFlag> flagList = this.flagList
		    System.Int32 local10 = c.chunkNo

		    MagicaCloth.PhysicsManagerParticleData/ParticleFlag item = flagList.Item

		    flagList.SetEnable(sw) //(Boolean sw)

		    if (sw == False)

		        System.Boolean isRestoreTransform = flagList.IsRestoreTransform()

		        if (isRestoreTransform != False)
		            MagicaCloth.FixedChunkNativeArray`1<System.Int32> restoreTransformIndexList = this.restoreTransformIndexList
		            System.Int32 local16 = c.chunkNo

		            System.Int32 item2 = restoreTransformIndexList.Item
		            MagicaCloth.MagicaPhysicsManager manager = this.manager

		            MagicaCloth.PhysicsManagerBoneData bone = manager.Bone

		            bone.RemoveRestoreBone(item2) //(Int32 restoreBoneIndex)
		            MagicaCloth.FixedChunkNativeArray`1<System.Int32> restoreTransformIndexList2 = this.restoreTransformIndexList
		            System.Int32 local23 = c.chunkNo

		            restoreTransformIndexList2.set_Item(local23, -1) //(Int32 index, T value)
		        endif
                

		        System.Boolean isReadTransform = flagList.IsReadTransform()

		        if (isReadTransform == False)
                    goto INSN_181C0947B
                endif
		        MagicaCloth.FixedChunkNativeArray`1<System.Int32> transformIndexList = this.transformIndexList
		        System.Int32 local27 = c.chunkNo

		        System.Int32 item3 = transformIndexList.Item

		        System.Boolean isUnityPhysics = transformIndexList.IsUnityPhysics()

		        if (isUnityPhysics == False)
                    goto INSN_181C0915F
                endif
		        MagicaCloth.MagicaPhysicsManager manager2 = this.manager

		        MagicaCloth.PhysicsManagerBoneData bone2 = manager2.Bone
		        ulong local35 = 0

		        bone2.ChangeUnityPhysicsCount(item3, local35) //(Int32 boneIndex, Boolean sw)

		        INSN_181C0915F:

		        System.Boolean isWriteTransform = bone2.IsWriteTransform()
		        if (isWriteTransform != False) System.Int32 local38 = c.chunkNo
		        MagicaCloth.MagicaPhysicsManager manager3 = this.manager

		        MagicaCloth.PhysicsManagerBoneData bone3 = manager3.Bone

		        System.Boolean boolean = bone3.RemoveBone(item3, local38) //(Int32 boneIndex, Int32 pindex)
		        MagicaCloth.FixedChunkNativeArray`1<System.Int32> transformIndexList2 = this.transformIndexList
		        System.Int32 local45 = c.chunkNo

		        transformIndexList2.set_Item(local45, -1) //(Int32 index, T value)
		    else

		        [instruction error - managed method being called is null]

		        if (funcTarget != 0)

		            UnityEngine.Transform transform = funcTarget.Invoke(local6) //(T arg)
		            ulong local49 = 0

		            System.Boolean boolean2 = UnityEngine.Object.op_Inequality(transform, local49) //(Object x, Object y)

		            if (boolean2 != False)

		                System.Boolean isReadTransform2 = transform.IsReadTransform()

		                if (isReadTransform2 != False)
		                    MagicaCloth.FixedChunkNativeArray`1<System.Int32> transformIndexList3 = this.transformIndexList
		                    System.Int32 local54 = c.chunkNo

		                    System.Int32 item4 = transformIndexList3.Item

		                    if (item4 == -1)

		                        System.Boolean isWriteTransform2 = transformIndexList3.IsWriteTransform()
		                        if (isWriteTransform2 != False) System.Int32 local58 = c.chunkNo

		                        System.Boolean isParentTransform = transformIndexList3.IsParentTransform()
		                        MagicaCloth.MagicaPhysicsManager manager4 = this.manager

		                        MagicaCloth.PhysicsManagerBoneData bone4 = manager4.Bone

		                        System.Int32 int32 = bone4.AddBone(transform, local58, isParentTransform) //(Transform target, Int32 pindex, Boolean addParent)
		                        MagicaCloth.FixedChunkNativeArray`1<System.Int32> transformIndexList4 = this.transformIndexList
		                        local58 = int32
		                        local58 = int32
		                        System.Int32 local67 = c.chunkNo

		                        transformIndexList4.set_Item(local67, local58) //(Int32 index, T value)

		                        System.Boolean isUnityPhysics2 = transformIndexList4.IsUnityPhysics()

		                        if (isUnityPhysics2 != False)
		                            MagicaCloth.MagicaPhysicsManager manager5 = this.manager

		                            MagicaCloth.PhysicsManagerBoneData bone5 = manager5.Bone

		                            bone5.ChangeUnityPhysicsCount(local58, True) //(Int32 boneIndex, Boolean sw)
		                        endif
                                
		                    endif
                            

		                    System.Boolean isRestoreTransform2 = transform.IsRestoreTransform()

		                    if (isRestoreTransform2 == False)
                                goto INSN_181C0947B
                            endif
		                    MagicaCloth.FixedChunkNativeArray`1<System.Int32> restoreTransformIndexList3 = this.restoreTransformIndexList
		                    System.Int32 local77 = c.chunkNo

		                    System.Int32 item5 = restoreTransformIndexList3.Item

		                    if (item5 != -1)
                                goto INSN_181C0947B
                            endif

		                    if ( == 0)
                                goto INSN_181C09381
                            endif

		                    TResult tResult = restoreTransformIndexList3.Invoke(local77) //(T arg)
		                      = .

		                    INSN_181C09381:

		                    if (tResult == 0)
                                goto INSN_181C093B5
                            endif

		                    TResult tResult2 = restoreTransformIndexList3.Invoke()

		                    INSN_181C093B5:
		                    Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity
		                    MagicaCloth.MagicaPhysicsManager manager6 = this.manager
		                    MagicaCloth.FixedChunkNativeArray`1<System.Int32> restoreTransformIndexList4 = this.restoreTransformIndexList

		                    MagicaCloth.PhysicsManagerBoneData bone6 = manager6.Bone
		                    MagicaCloth.FixedChunkNativeArray`1<System.Int32> transformIndexList5 = this.transformIndexList
		                    System.Int32 local87 = c.chunkNo

		                    System.Int32 item6 = transformIndexList5.Item

		                    System.Int32 int322 = bone6.AddRestoreBone()
		                    System.Int32 local91 = c.chunkNo

		                    restoreTransformIndexList4.set_Item(local91, int322) //(Int32 index, T value)
		                endif
                        
		                MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.PhysicsManagerParticleData/ParticleFlag> flagList2 = this.flagList
		                System.Int32 local93 = c.chunkNo

		                flagList2.set_Item()
		                local6 += 1
		            endif
                    
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerParticleData
	System.Void SetRadius(System.Int32 index, Unity.Mathematics.float3 radius)
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> radiusList = this.radiusList
		System.Single single = radius.z

		radiusList.set_Item()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerParticleData
	System.Void SetLocalPos(System.Int32 index, UnityEngine.Vector3 lpos)
		System.Single single = lpos.z
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> localPosList = this.localPosList

		[instruction error - managed method being called is null]
		  = single.

		localPosList.set_Item()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerParticleData
	System.Int32 get_Count()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.PhysicsManagerParticleData/ParticleFlag> flagList = this.flagList

		if (flagList != 0)

		    System.Int32 count = flagList.Count
		    ulong local4 = 0
		    System.Int32 local5 = count - 1

		    System.Int32 int32 = UnityEngine.Mathf.Max(local5, local4) //(Int32 a, Int32 b)
		    return int32
		endif
        
		ulong local7 = 0
		return local7



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerParticleData
	System.Int32 get_Length()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.PhysicsManagerParticleData/ParticleFlag> flagList = this.flagList

		if (flagList != 0)
		    System.Int32 nativeLength = flagList.nativeLength
		    return nativeLength
		endif
        
		return flagList



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerParticleData
	System.Int32 get_ColliderCount()
		System.Int32 colliderCount = this.colliderCount
		return colliderCount



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerParticleData
	System.Boolean IsValid(System.Int32 index)
		ulong local2 = 0
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.PhysicsManagerParticleData/ParticleFlag> flagList = this.flagList

		if (flagList != 0)
		endif
        

		if (index >= local2)
            goto INSN_181C08908
        endif

		MagicaCloth.PhysicsManagerParticleData/ParticleFlag item = flagList.Item

		System.Boolean isValid = .IsValid()
		return isValid

		INSN_181C08908:
		ulong local8 = 0
		return local8
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerParticleData
	System.Int32 GetTeamId(System.Int32 index)
		MagicaCloth.FixedChunkNativeArray`1<System.Int32> teamIdList = this.teamIdList

		System.Int32 item = teamIdList.Item
		return item
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerParticleData
	System.Void ResetFuturePredictionTransform(System.Int32 index)
		MagicaCloth.FixedChunkNativeArray`1<System.Int32> transformIndexList = this.transformIndexList

		System.Int32 item = transformIndexList.Item
		index = item
		MagicaCloth.MagicaPhysicsManager manager = this.manager

		MagicaCloth.PhysicsManagerBoneData bone = manager.Bone

		bone.ResetFuturePrediction(index) //(Int32 boneIndex)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerParticleData
	System.Void ResetFuturePredictionTransform(MagicaCloth.ChunkData c)
		ulong local2 = 0

		if ( > 0)
		    MagicaCloth.FixedChunkNativeArray`1<System.Int32> transformIndexList = this.transformIndexList

		    System.Int32 item = transformIndexList.Item
		    MagicaCloth.MagicaPhysicsManager manager = this.manager

		    MagicaCloth.PhysicsManagerBoneData bone = manager.Bone
		    MagicaCloth.FixedNativeList`1<System.Byte> boneFlagList = bone.boneFlagList

		    System.Byte item2 = boneFlagList.Item
		    MagicaCloth.FixedNativeList`1<System.Byte> boneFlagList2 = bone.boneFlagList

		    boneFlagList2.set_Item(item, item2) //(Int32 index, T value)
		    local2 += 1
		     += 1
		endwhile
        
		goto INSN_181C08DD1
        
		endif
    
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerParticleData
	MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> get_InNextPosList()

		if (this.nextPosSwitch == 0)
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> nextPos0List = this.nextPos0List
		    return nextPos0List
		endif
        
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> nextPos1List = this.nextPos1List
		return nextPos1List



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerParticleData
	MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> get_OutNextPosList()

		if (this.nextPosSwitch == 0)
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> nextPos1List = this.nextPos1List
		    return nextPos1List
		endif
        
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> nextPos0List = this.nextPos0List
		return nextPos0List



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerParticleData
	System.Void SwitchingNextPosList()
		System.Int32 nextPosSwitch = this.nextPosSwitch
		nextPosSwitch += 1
		nextPosSwitch += 1
		this.nextPosSwitch = nextPosSwitch
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerParticleData
	MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> get_InNextRotList()

		if (this.nextRotSwitch == 0)
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> nextRot0List = this.nextRot0List
		    return nextRot0List
		endif
        
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> nextRot1List = this.nextRot1List
		return nextRot1List



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerParticleData
	MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> get_OutNextRotList()

		if (this.nextRotSwitch == 0)
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> nextRot1List = this.nextRot1List
		    return nextRot1List
		endif
        
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> nextRot0List = this.nextRot0List
		return nextRot0List



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerParticleData
	System.Void SwitchingNextRotList()
		System.Int32 nextRotSwitch = this.nextRotSwitch
		nextRotSwitch += 1
		nextRotSwitch += 1
		this.nextRotSwitch = nextRotSwitch
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerParticleData
	System.Void UpdateBoneToParticle()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.PhysicsManagerParticleData/ParticleFlag> flagList = this.flagList

		if (flagList != 0)

		    System.Int32 count = flagList.Count
		    ulong local4 = 0
		    System.Int32 local5 = count - 1

		    System.Int32 int32 = UnityEngine.Mathf.Max(local5, local4) //(Int32 a, Int32 b)

		    if (int32 != 0)
		        MagicaCloth.MagicaPhysicsManager manager = this.manager

		        MagicaCloth.PhysicsManagerTeamData team = manager.Team
		        MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = team.teamDataList
		        Unity.Collections.NativeArray`1<T> nativeArray0 = teamDataList.nativeArray0
		        MagicaCloth.MagicaPhysicsManager manager2 = this.manager

		        MagicaCloth.PhysicsManagerTeamData team2 = manager2.Team
		        MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/WorldInfluence> teamWorldInfluenceList = team2.teamWorldInfluenceList
		        Unity.Collections.NativeArray`1<T> nativeArray02 = teamWorldInfluenceList.nativeArray0
		        MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.PhysicsManagerParticleData/ParticleFlag> flagList2 = this.flagList
		        Unity.Collections.NativeArray`1<T> nativeArray03 = flagList2.nativeArray0
		        MagicaCloth.FixedChunkNativeArray`1<System.Single> depthList = this.depthList
		        Unity.Collections.NativeArray`1<T> nativeArray04 = depthList.nativeArray0
		        MagicaCloth.FixedChunkNativeArray`1<System.Int32> transformIndexList = this.transformIndexList
		        MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> localPosList = this.localPosList
		        MagicaCloth.FixedChunkNativeArray`1<System.Int32> teamIdList = this.teamIdList
		        MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> velocityList = this.velocityList
		        MagicaCloth.MagicaPhysicsManager manager3 = this.manager

		        MagicaCloth.PhysicsManagerBoneData bone = manager3.Bone
		        MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> bonePosList = bone.bonePosList
		        MagicaCloth.MagicaPhysicsManager manager4 = this.manager

		        MagicaCloth.PhysicsManagerBoneData bone2 = manager4.Bone
		        MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion> boneRotList = bone2.boneRotList
		        MagicaCloth.MagicaPhysicsManager manager5 = this.manager

		        MagicaCloth.PhysicsManagerBoneData bone3 = manager5.Bone
		        MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> boneSclList = bone3.boneSclList
		        MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> posList = this.posList
		        MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> oldPosList = this.oldPosList
		        MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> oldRotList = this.oldRotList
		        MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> oldSlowPosList = this.oldSlowPosList
		        MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> rotList = this.rotList
		        MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> basePosList = this.basePosList
		        MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> baseRotList = this.baseRotList

		        if (this.nextPosSwitch == 0)
		        else
		            MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> nextPos1List = this.nextPos1List
		        endif
                
		        MagicaCloth.MagicaPhysicsManager manager6 = this.manager

		        MagicaCloth.PhysicsManagerCompute compute = manager6.Compute
		        MagicaCloth.MagicaPhysicsManager manager7 = this.manager

		        MagicaCloth.PhysicsManagerParticleData particle = manager7.Particle
		        MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.PhysicsManagerParticleData/ParticleFlag> flagList3 = particle.flagList

		        if (flagList3 == 0)
                    goto INSN_181C099EA
                endif

		        INSN_181C099EA:
		        MagicaCloth.MagicaPhysicsManager manager8 = this.manager

		        MagicaCloth.PhysicsManagerCompute compute2 = manager8.Compute
		        Unity.Jobs.JobHandle jobHandle = compute2.jobHandle
		        compute2.<RenderMeshWorker>k__BackingField = jobHandle
		        compute2.<RenderMeshWorker>k__BackingField = 
		        compute2.<RenderMeshWorker>k__BackingField = jobHandle
		        compute2.<RenderMeshWorker>k__BackingField = 
		        compute2.<RenderMeshWorker>k__BackingField = jobHandle
		        compute2.<RenderMeshWorker>k__BackingField = 
		        compute2.<RenderMeshWorker>k__BackingField = jobHandle
		        compute2.<RenderMeshWorker>k__BackingField = 

		        if (compute2 != 0)
                    goto INSN_181C09A30
                endif
		        compute2.<RenderMeshWorker>k__BackingField = jobHandle
		        compute2.<RenderMeshWorker>k__BackingField = 
		        compute2.<RenderMeshWorker>k__BackingField = jobHandle

		        Unity.Jobs.JobHandle jobHandle2 = Unity.Jobs.IJobParallelForExtensions.Schedule<MagicaCloth.PhysicsManagerParticleData/CopyBoneToParticleJob>()
		        compute.jobHandle = constant64
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerParticleData
	System.Void UpdateResetParticle()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.PhysicsManagerParticleData/ParticleFlag> flagList = this.flagList

		if (flagList != 0)

		    System.Int32 count = flagList.Count
		    ulong local4 = 0
		    System.Int32 local5 = count - 1

		    System.Int32 int32 = UnityEngine.Mathf.Max(local5, local4) //(Int32 a, Int32 b)

		    if (int32 != 0)
		        MagicaCloth.MagicaPhysicsManager manager = this.manager

		        MagicaCloth.PhysicsManagerTeamData team = manager.Team
		        MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = team.teamDataList
		        Unity.Collections.NativeArray`1<T> nativeArray0 = teamDataList.nativeArray0
		        MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.PhysicsManagerParticleData/ParticleFlag> flagList2 = this.flagList
		        Unity.Collections.NativeArray`1<T> nativeArray02 = flagList2.nativeArray0
		        MagicaCloth.FixedChunkNativeArray`1<System.Int32> teamIdList = this.teamIdList
		        Unity.Collections.NativeArray`1<T> nativeArray03 = teamIdList.nativeArray0
		        MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> basePosList = this.basePosList
		        Unity.Collections.NativeArray`1<T> nativeArray04 = basePosList.nativeArray0
		        MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> baseRotList = this.baseRotList
		        Unity.Collections.NativeArray`1<T> nativeArray05 = baseRotList.nativeArray0
		        MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> posList = this.posList
		        Unity.Collections.NativeArray`1<T> nativeArray06 = posList.nativeArray0
		        MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> rotList = this.rotList
		        Unity.Collections.NativeArray`1<T> nativeArray07 = rotList.nativeArray0
		        MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> oldPosList = this.oldPosList
		        Unity.Collections.NativeArray`1<T> nativeArray08 = oldPosList.nativeArray0
		        MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> oldRotList = this.oldRotList
		        Unity.Collections.NativeArray`1<T> nativeArray09 = oldRotList.nativeArray0
		        MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> oldSlowPosList = this.oldSlowPosList
		        Unity.Collections.NativeArray`1<T> nativeArray010 = oldSlowPosList.nativeArray0
		        MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> velocityList = this.velocityList
		        Unity.Collections.NativeArray`1<T> nativeArray011 = velocityList.nativeArray0

		        if (this.nextPosSwitch == 0)
		        else
		            MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> nextPos1List = this.nextPos1List
		        endif
                
		        Unity.Collections.NativeArray`1<T> nativeArray012 = nextPos1List.nativeArray0

		        if (this.nextRotSwitch != 0)
                    goto INSN_181C0A095
                endif

		        INSN_181C0A095:
		        MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> nextRot1List = this.nextRot1List
		        Unity.Collections.NativeArray`1<T> nativeArray013 = nextRot1List.nativeArray0
		        MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> localPosList = this.localPosList
		        Unity.Collections.NativeArray`1<T> nativeArray014 = localPosList.nativeArray0
		        MagicaCloth.MagicaPhysicsManager manager2 = this.manager

		        MagicaCloth.PhysicsManagerCompute compute = manager2.Compute
		        MagicaCloth.MagicaPhysicsManager manager3 = this.manager

		        MagicaCloth.PhysicsManagerParticleData particle = manager3.Particle
		        MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.PhysicsManagerParticleData/ParticleFlag> flagList3 = particle.flagList

		        if (flagList3 == 0)
                    goto INSN_181C0A12B
                endif

		        INSN_181C0A12B:
		        MagicaCloth.MagicaPhysicsManager manager4 = this.manager

		        MagicaCloth.PhysicsManagerCompute compute2 = manager4.Compute
		        Unity.Jobs.JobHandle jobHandle = compute2.jobHandle

		        Unity.Jobs.JobHandle jobHandle2 = Unity.Jobs.IJobParallelForExtensions.Schedule<MagicaCloth.PhysicsManagerParticleData/ResetParticleJob>()
		        compute.jobHandle = constant50
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerParticleData
	System.Boolean UpdateParticleToBone()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.PhysicsManagerParticleData/ParticleFlag> flagList = this.flagList

		if (flagList != 0)

		    System.Int32 count = flagList.Count
		    ulong local4 = 0
		    System.Int32 local5 = count - 1

		    System.Int32 int32 = UnityEngine.Mathf.Max(local5, local4) //(Int32 a, Int32 b)

		    if (int32 > 0)
		        MagicaCloth.MagicaPhysicsManager manager = this.manager

		        MagicaCloth.PhysicsManagerBoneData bone = manager.Bone
		        MagicaCloth.FixedTransformAccessArray writeBoneList = bone.writeBoneList

		        System.Int32 count2 = writeBoneList.Count

		        if (count2 > 0)
		            MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.PhysicsManagerParticleData/ParticleFlag> flagList2 = this.flagList
		            Unity.Collections.NativeArray`1<T> nativeArray0 = flagList2.nativeArray0
		            MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> posList = this.posList
		            Unity.Collections.NativeArray`1<T> nativeArray02 = posList.nativeArray0
		            MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> rotList = this.rotList
		            Unity.Collections.NativeArray`1<T> nativeArray03 = rotList.nativeArray0
		            MagicaCloth.MagicaPhysicsManager manager2 = this.manager

		            MagicaCloth.PhysicsManagerBoneData bone2 = manager2.Bone
		            MagicaCloth.ExNativeMultiHashMap`2<System.Int32,System.Int32> writeBoneParticleIndexMap = bone2.writeBoneParticleIndexMap
		            Unity.Collections.NativeMultiHashMap`2<TKey,TValue> nativeMultiHashMap = writeBoneParticleIndexMap.nativeMultiHashMap
		            MagicaCloth.MagicaPhysicsManager manager3 = this.manager

		            MagicaCloth.PhysicsManagerBoneData bone3 = manager3.Bone
		            MagicaCloth.FixedNativeList`1<System.Int32> writeBoneIndexList = bone3.writeBoneIndexList
		            Unity.Collections.NativeArray`1<T> nativeArray04 = writeBoneIndexList.nativeArray0
		            MagicaCloth.MagicaPhysicsManager manager4 = this.manager

		            MagicaCloth.PhysicsManagerBoneData bone4 = manager4.Bone
		            MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> bonePosList = bone4.bonePosList
		            Unity.Collections.NativeArray`1<T> nativeArray05 = bonePosList.nativeArray0
		            MagicaCloth.MagicaPhysicsManager manager5 = this.manager

		            MagicaCloth.PhysicsManagerBoneData bone5 = manager5.Bone
		            MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion> boneRotList = bone5.boneRotList
		            Unity.Collections.NativeArray`1<T> nativeArray06 = boneRotList.nativeArray0
		            MagicaCloth.MagicaPhysicsManager manager6 = this.manager

		            MagicaCloth.PhysicsManagerCompute compute = manager6.Compute
		            MagicaCloth.MagicaPhysicsManager manager7 = this.manager

		            MagicaCloth.PhysicsManagerBoneData bone6 = manager7.Bone
		            MagicaCloth.FixedTransformAccessArray writeBoneList2 = bone6.writeBoneList
		            MagicaCloth.MagicaPhysicsManager manager8 = this.manager

		            MagicaCloth.PhysicsManagerCompute compute2 = manager8.Compute
		            Unity.Jobs.JobHandle jobHandle = compute2.jobHandle

		            Unity.Jobs.JobHandle jobHandle2 = Unity.Jobs.IJobParallelForExtensions.Schedule<MagicaCloth.PhysicsManagerParticleData/CopyParticleToBoneJob>()
		            compute.jobHandle = constant48
		        else
		            ulong local54 = 0
		        endif
                
		        return local54
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerParticleData
	System.Void .ctor()

		base..ctor()
		return



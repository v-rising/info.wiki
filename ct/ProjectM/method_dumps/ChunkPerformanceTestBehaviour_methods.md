Type: ChunkPerformanceTestBehaviour


	Generated Pseudocode:

	Declaring Type: ChunkPerformanceTestBehaviour
	System.Void Start()

		UnityEngine.ComputeShader computeShader = UnityEngine.Resources.Load<UnityEngine.ComputeShader>("HeatMapShader") //(String path)
		this.ComputeShader = computeShader
		UnityEngine.ComputeShader computeShader2 = this.ComputeShader
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(computeShader2, local4) //(Object x, Object y)

		if (boolean != False)

		    UnityEngine.Debug.LogError("Unable to locate Heatmap Compute Buffer, no heatmap will be generated for this chunk performance test") //(Object message)
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ChunkPerformanceTestBehaviour
	System.Void SetTestDataAndStart(ChunkPerformanceTestBehaviour/TestSettings data)
		this.CurrentTestData = data
		ChunkPerformanceTestBehaviour/TestSettings currentTestData = this.CurrentTestData
		System.Collections.Generic.List`1<UnityEngine.Vector2Int> chunksToTest = currentTestData.ChunksToTest
		System.Int32 _size = chunksToTest._size
		this.NumTestChunks = _size
		this.CurrentTestPhase = 1
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ChunkPerformanceTestBehaviour
	System.Void Update()
		ChunkPerformanceTestBehaviour/TestPhase currentTestPhase = this.CurrentTestPhase

		if (currentTestPhase <= 8)
		     += constant9
		    ChunkPerformanceTestBehaviour/TestSettings currentTestData = this.CurrentTestData
		    this.TestEnd = False
		    System.Collections.Generic.List`1<UnityEngine.Vector2Int> chunksToTest = currentTestData.ChunksToTest
		    System.Int32 chunksTested = this.ChunksTested
		    ulong local5 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = chunksToTest._items
		    T t = _items[chunksTested]
		    ulong local8 = 0
		    this.StartTilePosition = 
		    this.StartTilePosition.y = 

		    UnityEngine.Vector2 zero = UnityEngine.Vector2.zero
		    ulong local10 = 0
		    this.CurrentTilePosition = zero
		    this.CurrentTilePosition.y = 0

		    UnityEngine.Vector2Int zero2 = UnityEngine.Vector2Int.zero
		    this.IterationsXY = zero2
		    ChunkPerformanceTestBehaviour/ChunkData chunkData = new ChunkPerformanceTestBehaviour/ChunkData()
		    ulong local13 = 0

		    chunkData..ctor()
		    this.CurrentChunk = chunkData
		    this.CurrentTestPhase = 2
		    ulong local16 = 0

		    System.Single deltaTime = UnityEngine.Time.deltaTime
		    ChunkPerformanceTestBehaviour/TestSettings currentTestData2 = this.CurrentTestData
		    this.TimeSinceLastSample = deltaTime
		    System.Int64 local19 = 3
		    this.TimeSinceLastSample = 0
		    this.CurrentTestPhase = local19
		    ChunkPerformanceTestBehaviour/TestSettings currentTestData3 = this.CurrentTestData
		    UnityEngine.Vector2Int iterationsXY = this.IterationsXY
		    System.Single local23 =  * currentTestData3.JumpDist
		    System.Single local24 =  * currentTestData3.JumpDist
		    ulong local25 = 0
		    deltaTime = local23
		    this.CurrentTilePosition = local23
		    this.CurrentTilePosition.y = local24

		    ..ctor(iterationsXY, local13) //(Vector2Int id, Vector2 position)
		    this.CurrentSample = local25
		    this.CurrentTestPhase = 4
		    this.CurrentSample.Frames = local25
		    local24 = local27

		    ChunkPerformanceTester.TeleportPlayer()
		    ulong local29 = 0

		    System.Single deltaTime2 = UnityEngine.Time.deltaTime
		    ChunkPerformanceTestBehaviour/TestSettings currentTestData4 = this.CurrentTestData
		    this.TimeSinceLastSample = deltaTime2
		    this.CurrentTestPhase = 5
		    this.TimeSinceLastSample = 0
		    ulong local32 = 0

		    System.Single deltaTime3 = UnityEngine.Time.deltaTime
		    local24 = deltaTime3

		    .AddSampleData(local24) //(Single deltaTime)
		    ChunkPerformanceTestBehaviour/TestSettings currentTestData5 = this.CurrentTestData
		    this.TimeSinceLastSample = deltaTime3
		    this.CurrentTestPhase = 6
		    this.TimeSinceLastSample = 0

		    .CalcFPS()
		    ChunkPerformanceTestBehaviour/TestSettings currentTestData6 = this.CurrentTestData
		    System.Int32 int32 = this.IterationsXY.m_Y
		    int32 += 1

		    if (int32 < currentTestData6.YJumpsPerChunk)
		    else
		        this.IterationsXY.m_Y = 0
		        ChunkPerformanceTestBehaviour/TestSettings currentTestData7 = this.CurrentTestData
		        System.Int32 xJumpsPerChunk = currentTestData7.XJumpsPerChunk
		        System.Boolean local41 = this.IterationsXY <= xJumpsPerChunk
		        this.TestEnd = local41
		    endif
            
		    ChunkPerformanceTestBehaviour/ChunkData currentChunk = this.CurrentChunk
		    ChunkPerformanceTestBehaviour/SampleData currentSample = this.CurrentSample
		    System.Int32 frames = this.CurrentSample.Frames

		    currentChunk.AddSample(currentSample) //(SampleData sample)
		    System.Int64 local47 = 3
		    this.CurrentTestPhase = local47
		    System.Collections.Generic.List`1<ChunkPerformanceTestBehaviour/ChunkData> chunkSampleData = this.ChunkSampleData
		    ChunkPerformanceTestBehaviour/ChunkData currentChunk2 = this.CurrentChunk

		    chunkSampleData.Add(currentChunk2) //(T item)
		    System.Int32 chunksTested2 = this.ChunksTested
		    chunksTested2 += 1
		    System.Int64 local52 = 1
		    this.CurrentTestPhase = local52
		    UnityEngine.ComputeShader computeShader = this.ComputeShader
		    ulong local55 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(computeShader, local55) //(Object x, Object y)

		    if (boolean == False)
                goto INSN_1823E6AC6
            endif
		    ChunkPerformanceTestBehaviour/TestSettings currentTestData8 = this.CurrentTestData
		    System.Collections.Generic.List`1<ChunkPerformanceTestBehaviour/ChunkData> chunkSampleData2 = this.ChunkSampleData
		    UnityEngine.ComputeShader computeShader2 = this.ComputeShader
		    System.Int32 xJumpsPerChunk2 = currentTestData8.XJumpsPerChunk
		    System.Int32 samplesTaken = this.SamplesTaken

		    ChunkPerformanceTester.DrawHeatMapAndExport(chunkSampleData2, computeShader2, xJumpsPerChunk2, samplesTaken) //(List`1 chunkData, ComputeShader cs, Int32 jumpsPerChunk, Int32 numTotalSamples)

		    INSN_1823E6AC6:

		    UnityEngine.GameObject gameObject = base.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ChunkPerformanceTestBehaviour
	System.Void CalculateNextTeleportPosition()
		ChunkPerformanceTestBehaviour/TestSettings currentTestData = this.CurrentTestData
		System.Single local2 =  * currentTestData.JumpDist
		System.Single local3 =  * currentTestData.JumpDist
		this.CurrentTilePosition = local2
		this.CurrentTilePosition.y = local3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ChunkPerformanceTestBehaviour
	System.Void ExportTestResults()
		UnityEngine.ComputeShader computeShader = this.ComputeShader
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(computeShader, local3) //(Object x, Object y)

		if (boolean != False)
		    ChunkPerformanceTestBehaviour/TestSettings currentTestData = this.CurrentTestData
		    System.Collections.Generic.List`1<ChunkPerformanceTestBehaviour/ChunkData> chunkSampleData = this.ChunkSampleData
		    UnityEngine.ComputeShader computeShader2 = this.ComputeShader
		    System.Int32 samplesTaken = this.SamplesTaken
		    System.Int32 xJumpsPerChunk = currentTestData.XJumpsPerChunk

		    ChunkPerformanceTester.DrawHeatMapAndExport(chunkSampleData, computeShader2, xJumpsPerChunk, samplesTaken) //(List`1 chunkData, ComputeShader cs, Int32 jumpsPerChunk, Int32 numTotalSamples)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ChunkPerformanceTestBehaviour
	System.Void .ctor()
		System.Collections.Generic.List`1<ChunkPerformanceTestBehaviour/ChunkData> list = new System.Collections.Generic.List`1<ChunkPerformanceTestBehaviour/ChunkData>()

		list..ctor()
		this.ChunkSampleData = list

		base..ctor()
		return



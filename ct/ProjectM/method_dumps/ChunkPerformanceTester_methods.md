Type: ChunkPerformanceTester


	Generated Pseudocode:

	Declaring Type: ChunkPerformanceTester
	static System.Single ApproximateTestTime(System.Single distBetweenSamples, System.Int32 numChunks)
		 += 1
		System.Single avoidSyncSpikeTimeInterval = ChunkPerformanceTester.AvoidSyncSpikeTimeInterval
		return avoidSyncSpikeTimeInterval



	Generated Pseudocode:

	Declaring Type: ChunkPerformanceTester
	static System.Void SetTeleportCommand(Engine.Console.DefaultConsoleCommand teleportCommand)
		 += 8
		ChunkPerformanceTester.TestRunner = teleportCommand



	Generated Pseudocode:

	Declaring Type: ChunkPerformanceTester
	static System.Void RunTest(System.Collections.Generic.List`1<UnityEngine.Vector2Int> chunkCoordinates, System.Single distBetweenSamples)
		ChunkPerformanceTestBehaviour/TestSettings testSettings = new ChunkPerformanceTestBehaviour/TestSettings()

		testSettings..ctor()
		testSettings.JumpDist = distBetweenSamples
		testSettings.ChunksToTest = chunkCoordinates
		 += 1
		testSettings.XJumpsPerChunk = Math
		testSettings.YJumpsPerChunk = Math
		System.Single chunkLoadTimeInterval = ChunkPerformanceTester.ChunkLoadTimeInterval
		testSettings.ChunkLoadTimeInterval = chunkLoadTimeInterval
		System.Single sampleTimeInterval = ChunkPerformanceTester.SampleTimeInterval
		testSettings.SampleTimeInterval = sampleTimeInterval
		System.Single avoidSyncSpikeTimeInterval = ChunkPerformanceTester.AvoidSyncSpikeTimeInterval
		testSettings.AvoidSyncSpikeTimeInterval = avoidSyncSpikeTimeInterval
		UnityEngine.GameObject gameObject = new UnityEngine.GameObject()

		gameObject..ctor("ChunkTestRunner") //(String name)

		ChunkPerformanceTestBehaviour chunkPerformanceTestBehaviour = gameObject.AddComponent<ChunkPerformanceTestBehaviour>()
		chunkPerformanceTestBehaviour.CurrentTestData = testSettings
		ChunkPerformanceTestBehaviour/TestSettings currentTestData = chunkPerformanceTestBehaviour.CurrentTestData
		System.Collections.Generic.List`1<UnityEngine.Vector2Int> chunksToTest = currentTestData.ChunksToTest
		System.Int32 _size = chunksToTest._size
		chunkPerformanceTestBehaviour.NumTestChunks = _size
		chunkPerformanceTestBehaviour.CurrentTestPhase = 1
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ChunkPerformanceTester
	static System.Void TeleportPlayer(System.Single tilePosX, System.Single tilePosY)
		Engine.Console.DefaultConsoleCommand teleportCommand = ChunkPerformanceTester.TeleportCommand
		System.String teleportFullCommand = ChunkPerformanceTester.TeleportFullCommand
		System.String teleportArgumentString = ChunkPerformanceTester.TeleportArgumentString

		System.String string = System.String.Format()

		System.String string2 = System.String.Concat(teleportArgumentString, string) //(String str0, String str1)

		teleportCommand.ExecuteCommand(teleportFullCommand, string2) //(String fullCommand, String argumentString)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ChunkPerformanceTester
	static System.Void DrawHeatMapAndExport(System.Collections.Generic.List`1<ChunkPerformanceTestBehaviour/ChunkData> chunkData, UnityEngine.ComputeShader cs, System.Int32 jumpsPerChunk, System.Int32 numTotalSamples)
		System.Int32 _size = chunkData._size

		System.Int32 int32 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<ChunkPerformanceTester/Chunk>()
		UnityEngine.ComputeBuffer computeBuffer = new UnityEngine.ComputeBuffer()
		jumpsPerChunk = int32

		computeBuffer..ctor(_size, jumpsPerChunk) //(Int32 count, Int32 stride)

		System.Int32 int322 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<ChunkPerformanceTester/Sample>()
		int32 = int322
		UnityEngine.ComputeBuffer computeBuffer2 = new UnityEngine.ComputeBuffer()
		jumpsPerChunk = int32
		_size = numTotalSamples

		computeBuffer2..ctor(_size, jumpsPerChunk) //(Int32 count, Int32 stride)
		ulong local11 = 0

		ChunkPerformanceTester.ConvertChunkDataToBufferData()
		UnityEngine.RenderTexture renderTexture = new UnityEngine.RenderTexture()
		_size = jumpsPerChunk

		renderTexture..ctor()
		ulong local16 = 0

		renderTexture.enableRandomWrite = True

		System.Boolean boolean = renderTexture.Create()
		ulong local19 = 0

		UnityEngine.RenderTexture active = UnityEngine.RenderTexture.GetActive()

		UnityEngine.RenderTexture.SetActive(renderTexture) //(RenderTexture rt)

		UnityEngine.Color black = UnityEngine.Color.black

		UnityEngine.GL.Clear(True, True, local16) //(Boolean clearDepth, Boolean clearColor, Color backgroundColor)

		UnityEngine.RenderTexture.SetActive(active) //(RenderTexture rt)

		System.Int32 int323 = cs.FindKernel("DrawHeatMap") //(String name)

		cs.SetFloat("MaxFPS", 60) //(String name, Single val)

		cs.SetFloat("MinFPS", 5) //(String name, Single val)

		cs.SetInt("TextureHeight", jumpsPerChunk) //(String name, Int32 val)

		cs.SetInt("ChunkSize", jumpsPerChunk) //(String name, Int32 val)

		cs.SetTexture(int323, "HeatMapResult", renderTexture) //(Int32 kernelIndex, String name, Texture texture)

		cs.SetBuffer()

		cs.SetBuffer()
		System.Single local32 =  * 0.015625

		cs.Dispatch()

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		ulong local37 = 0

		[instruction error - managed method being called is null]

		System.Int32 width = renderTexture.width
		int323 = width

		System.Int32 height = renderTexture.height
		UnityEngine.Texture2D texture2D = new UnityEngine.Texture2D()

		texture2D..ctor(int323, height, 20, local11, local41) //(Int32 width, Int32 height, TextureFormat textureFormat, Boolean mipChain, Boolean linear)

		[instruction error - managed method being called is null]

		System.Int32 width2 = renderTexture.width
		height = width2

		System.Int32 height2 = renderTexture.height
		ulong local45 = 0

		[instruction error - managed method being called is null]

		texture2D.ReadPixels()

		texture2D.Apply()

		System.String string = System.String.Concat("C:\Chunk Performance Results\", "Heatmap.png") //(String str0, String str1)

		System.Boolean boolean2 = System.IO.Directory.Exists("C:\Chunk Performance Results\") //(String path)

		if (boolean2 == False)

		    System.IO.DirectoryInfo directoryInfo = System.IO.Directory.CreateDirectory("C:\Chunk Performance Results\") //(String path)
		endif
        

		System.Byte[] byteArray = UnityEngine.ImageConversion.EncodeToPNG(texture2D) //(Texture2D tex)

		System.IO.File.WriteAllBytes(string, byteArray) //(String path, Byte[] bytes)

		[instruction error - managed method being called is null]

		System.String string2 = System.String.Concat("C:\Chunk Performance Results\", "ChunkPerformanceResultLog.txt") //(String str0, String str1)

		ChunkPerformanceTester.ExportResultLog()

		UnityEngine.Debug.Log("Exported resulting heatmap from chunk performance test") //(Object message)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ChunkPerformanceTester
	static System.Void ConvertChunkDataToBufferData(System.Int32& NumSamples, System.Collections.Generic.List`1<ChunkPerformanceTestBehaviour/ChunkData>& chunkData, UnityEngine.ComputeBuffer& chunkBuffer, UnityEngine.ComputeBuffer& sampleBuffer, UnityEngine.Vector2& MinMaxFPS)
		//UNKNOWN CLASS OFFSET READ HERE
		ChunkPerformanceTester/Chunk[] local5 = new ChunkPerformanceTester/Chunk[chunkData]
		ChunkPerformanceTester/Sample[] local6 = new ChunkPerformanceTester/Sample[0]
		ulong local7 = 0
		System.Int64 local8 = 32

		if (local7 < local5.Length)
		    ulong local9 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    //UNKNOWN CLASS OFFSET READ HERE
		    ChunkPerformanceTester/Sample local10 = local6[local8]
		    System.Int32 0 = 0
		    local5[0] = 
		    local5[0] = 
		    local5[1] = local7
		      = local10.
		    //UNKNOWN CLASS OFFSET READ HERE

		    if (local7 < 0)
		        ulong local11 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        //UNKNOWN CLASS OFFSET READ HERE
		        local7 += 1
		        local7 += 1
		        local7 += 28
		        local6[0] = constant23
		    endif
            
		    local7 += 1
		    local8 += 8
		endif
        
		. = 4286578688
		System.Int32 length = local6.Length

		if (local7 >= length)
            goto INSN_1823E6F1B
        endif
		ChunkPerformanceTester/Sample sample = local6[local7]

		if ( <= sample)
            goto INSN_1823E6F08
        endif

		INSN_1823E6F08:
		local7 += 1

		INSN_1823E6F1B:

		.SetData(local5) //(Array data)

		.SetData(local6) //(Array data)
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ChunkPerformanceTester
	static System.Void ExportResultLog(System.String exportPath, System.Collections.Generic.List`1<ChunkPerformanceTestBehaviour/ChunkData>& chunkData, System.Single minFPS, System.Single maxFPS)

		System.IO.StreamWriter streamWriter = System.IO.File.CreateText(exportPath) //(String path)
		ulong local6 = 0

		System.DateTime now = System.DateTime.Now

		System.Globalization.CultureInfo cultureInfo = System.Globalization.CultureInfo.CreateSpecificCulture("en-US") //(String name)

		System.String string = .ToString("f", cultureInfo) //(String format, IFormatProvider provider)

		System.String string2 = System.String.Concat("Chunk Performance Test Results (Test Performed at: ", string, ")") //(String str0, String str1, String str2)

		streamWriter.WriteLine(string2) //(String value)

		System.String string3 = System.String.Format("Fixed HeatMap Range: Min FPS: {0}, Max FPS: {1}", string2, string2) //(String format, Object arg0, Object arg1)

		streamWriter.WriteLine(string3) //(String value)

		System.String string4 = System.String.Format("Min FPS: {0}, Max FPS: {1}", string3, string3) //(String format, Object arg0, Object arg1)

		streamWriter.WriteLine(string4) //(String value)

		streamWriter.WriteLine("-Log Start-") //(String value)

		streamWriter.WriteLine("") //(String value)
		ulong local18 = 0
		ulong local19 = 0
		System.Int64 local20 = 32
		ulong local21 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		//UNKNOWN CLASS OFFSET READ HERE

		System.String string5 = System.String.Format()

		streamWriter.WriteLine(string5) //(String value)
		ulong local24 = 0
		ulong local25 = 0
		//UNKNOWN CLASS OFFSET READ HERE

		if (local24 < string5)
		    ulong local26 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    //UNKNOWN CLASS OFFSET READ HERE
		    System.Int64 local27 = 4
		    System.Object[] local28 = new System.Object[4]
		    local28[0] = local29
		    local28[1] = local30
		    local28[2] = local30
		    local28[3] = local30

		    System.String string6 = System.String.Format("Sample <{0}, {1}> Average FPS: {2} Position: {3}", local28) //(String format, Object[] args)

		    streamWriter.WriteLine(string6) //(String value)
		    local24 += 1
		    local25 += 28
		endif
        

		streamWriter.WriteLine("") //(String value)
		local19 += 1
		local20 += 8
		local18 = local19
		endwhile
    

		streamWriter.WriteLine("-Log End-") //(String value)

		streamWriter.Close()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ChunkPerformanceTester
	static System.Void .cctor()
		 += 16
		ChunkPerformanceTester.TestRunner = "teleport"
		 += 24
		ChunkPerformanceTester.TestRunner = "Self TilePosition "
		. = 1067869798
		. = 1036831949
		. = 1065353216
		return



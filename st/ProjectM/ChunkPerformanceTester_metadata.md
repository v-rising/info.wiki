Type: ChunkPerformanceTester:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ChunkPerformanceTester/Chunk
		ChunkPerformanceTester/Sample

	Static Field: TestRunner
		Type: ChunkPerformanceTestBehaviour
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: ChunkSizeX
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 320

	Static Field: FPS_MIN
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 5

	Static Field: FPS_MAX
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 60

	Static Field: TeleportCommand
		Type: Engine.Console.DefaultConsoleCommand
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: TeleportFullCommand
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Static Field: TeleportArgumentString
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Static Field: ChunkLoadTimeInterval
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Static Field: SampleTimeInterval
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Static Field: AvoidSyncSpikeTimeInterval
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Method: ApproximateTestTime:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x049B5360
		Ram Offset 0x1849b5f60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: distBetweenSamples
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: numChunks
			Type: System.Int32
			Default Value: 
	Method: SetTeleportCommand:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049B65D0
		Ram Offset 0x1849b71d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teleportCommand
			Type: Engine.Console.DefaultConsoleCommand
			Default Value: 
	Method: RunTest:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049B63C0
		Ram Offset 0x1849b6fc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunkCoordinates
			Type: System.Collections.Generic.List`1<UnityEngine.Vector2Int>
			Default Value: 
		Parameter 1:
			Name: distBetweenSamples
			Type: System.Single
			Default Value: 32
	Method: TeleportPlayer:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049B6640
		Ram Offset 0x1849b7240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tilePosX
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: tilePosY
			Type: System.Single
			Default Value: 
	Method: DrawHeatMapAndExport:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049B5750
		Ram Offset 0x1849b6350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunkData
			Type: System.Collections.Generic.List`1<ChunkPerformanceTestBehaviour/ChunkData>
			Default Value: 
		Parameter 1:
			Name: cs
			Type: UnityEngine.ComputeShader
			Default Value: 
		Parameter 2:
			Name: jumpsPerChunk
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: numTotalSamples
			Type: System.Int32
			Default Value: 
	Method: ConvertChunkDataToBufferData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049B5460
		Ram Offset 0x1849b6060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: NumSamples
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: chunkData
			Type: System.Collections.Generic.List`1<ChunkPerformanceTestBehaviour/ChunkData>
			Default Value: 
		Parameter 2:
			Name: chunkBuffer
			Type: UnityEngine.ComputeBuffer
			Default Value: 
		Parameter 3:
			Name: sampleBuffer
			Type: UnityEngine.ComputeBuffer
			Default Value: 
		Parameter 4:
			Name: MinMaxFPS
			Type: UnityEngine.Vector2
			Default Value: 
	Method: ExportResultLog:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049B5D70
		Ram Offset 0x1849b6970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: exportPath
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: chunkData
			Type: System.Collections.Generic.List`1<ChunkPerformanceTestBehaviour/ChunkData>
			Default Value: 
		Parameter 2:
			Name: minFPS
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: maxFPS
			Type: System.Single
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x049B6760
		Ram Offset 0x1849b7360
		Virtual Method Slot: 65535

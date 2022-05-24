Type: ChunkData


	Generated Pseudocode:

	Declaring Type: ChunkPerformanceTestBehaviour/ChunkData
	System.Void .ctor(UnityEngine.Vector2Int id)
		System.Collections.Generic.List`1<ChunkPerformanceTestBehaviour/SampleData> list = new System.Collections.Generic.List`1<ChunkPerformanceTestBehaviour/SampleData>()

		list..ctor()
		this.Samples = list

		base..ctor()
		this.ID = id
		return



	Generated Pseudocode:

	Declaring Type: ChunkPerformanceTestBehaviour/ChunkData
	System.Void AddSample(ChunkPerformanceTestBehaviour/SampleData sample)
		System.Collections.Generic.List`1<ChunkPerformanceTestBehaviour/SampleData> samples = this.Samples
		System.Int32 frames = sample.Frames

		samples.Add()
		return
		throw new System.NullReferenceException()



Type: UnregisterDeletedLoadRequestsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainManager/UnregisterDeletedLoadRequestsJob
	System.Void Execute()
		ulong local1 = 0
		System.Int32 2 = 2

		Unity.Collections.NativeKeyValueArrays`2<TKey,TValue> keyValueArrays = .GetKeyValueArrays()
		ulong local3 = 0
		Unity.Collections.NativeArray`1<TValue> values = keyValueArrays.Values

		System.Int32 length = .Length

		if (length > 0)

		    System.Boolean boolean = this.HasComponent()

		    if (boolean == False)

		        System.Boolean boolean2 = .Remove()

		        System.String string = System.String.Format()

		        UnityEngine.Debug.LogError(string) //(Object message)
		    endif
            
		    local3 += 1
		    local3 += 8
		    local3 += 12

		    System.Int32 length2 = .Length
		endif
        
		return



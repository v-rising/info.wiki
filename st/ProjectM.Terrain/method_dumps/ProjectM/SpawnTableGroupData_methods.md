Type: SpawnTableGroupData


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnTableGroupData
	ProjectM.SpawnTableGroupData Clone()
		ProjectM.SpawnTableGroupData spawnTableGroupData = new ProjectM.SpawnTableGroupData()

		UnityEngine.Color white = UnityEngine.Color.white
		spawnTableGroupData.GroupDebugColor = constant7

		spawnTableGroupData..ctor()
		ProjectM.SpawnTableGroupData/Entry[] spawnTable = this.SpawnTable
		ulong local6 = 0

		if (spawnTable != 0)
		    System.Int32 length = spawnTable.Length
		else
		endif
        
		ProjectM.SpawnTableGroupData/Entry[] local8 = new ProjectM.SpawnTableGroupData/Entry[local6]
		spawnTableGroupData.SpawnTable = local8
		UnityEngine.Color groupDebugColor = this.GroupDebugColor
		spawnTableGroupData.GroupDebugColor = groupDebugColor
		ProjectM.SpawnTableGroupData/Entry[] spawnTable2 = spawnTableGroupData.SpawnTable

		if (local6 >= spawnTable2.Length)
            goto INSN_181114D8A
        endif
		ProjectM.SpawnTableGroupData/Entry[] spawnTable3 = this.SpawnTable
		ProjectM.SpawnTableGroupData/Entry entry = spawnTable3[local6]

		if (entry == 0)
            goto INSN_181114D86
        endif

		ProjectM.SpawnTableGroupData/Entry entry2 = entry.Clone()
		throw new System.IndexOutOfRangeException()

		INSN_181114D86:
		local6 += 1

		INSN_181114D8A:
		return spawnTableGroupData
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnTableGroupData
	System.Void .ctor()

		UnityEngine.Color white = UnityEngine.Color.white
		this.GroupDebugColor = constant2

		base..ctor()
		return



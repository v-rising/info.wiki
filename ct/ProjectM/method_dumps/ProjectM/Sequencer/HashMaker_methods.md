Type: HashMaker


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.HashMaker
	System.Void .ctor(System.Int32 seed)
		this._Seed = seed
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.HashMaker
	System.Int32 Generate(System.Int32 currentHash, System.Int32 currentSettingHash, System.Boolean use)
		 += 1
		this._Current = constant1

		if (use != False)
		    System.Int64 local4 = constant1 * 0x5ABB73B7
		    System.Int32 _Seed = this._Seed
		    _Seed -= local4
		    System.Int32 local6 = _Seed * currentHash
		    local6 += currentSettingHash
		    return local6
		endif
        
		return currentHash



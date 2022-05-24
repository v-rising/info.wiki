Type: AttachParentIdSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.AttachParentIdSystem
	System.Int32 GetHighestParentIdIndex()
		System.Int32 _CurrentIndex = this._CurrentIndex
		return _CurrentIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.AttachParentIdSystem
	System.Void OnCreate()
		ulong local1 = 0
		System.Int32 4 = 4

		..ctor(0x800, 4) //(Int32 initialCapacity, Allocator allocator)
		ulong local3 = 0
		this._FreeIndexes = local1

		base.Enabled = local3
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AttachParentIdSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AttachParentIdSystem
	System.Int32 GetFreeParentIndex()

		if (constant1 == 0)
		endif
        

		System.Int32 length = .Length
		System.Int32 _CurrentIndex = this._CurrentIndex
		System.Int32 local3 = _CurrentIndex + 1
		this._CurrentIndex = local3
		return _CurrentIndex

		System.Int32 length2 = .Length
		System.Int32 local5 = length2 - 1

		System.Int32 item = .Item

		System.Int32 length3 = .Length
		System.Int32 local8 = length3 - 1

		.RemoveAt(local8) //(Int32 index)
		length3 = item
		return length3



	Generated Pseudocode:

	Declaring Type: ProjectM.AttachParentIdSystem
	System.Void ReturnId(System.Int32 index)

		.Add()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AttachParentIdSystem
	System.Void OnUpdate()



	Generated Pseudocode:

	Declaring Type: ProjectM.AttachParentIdSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AttachParentIdSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return



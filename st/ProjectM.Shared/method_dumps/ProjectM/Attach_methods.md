Type: Attach


	Generated Pseudocode:

	Declaring Type: ProjectM.Attach
	System.Void .ctor(Unity.Entities.Entity parent)
		ulong local2 = 0

		[instruction error - managed method being called is null]

		System.Boolean boolean = Unity.Entities.Entity.op_Equality(parent, parent) //(Entity lhs, Entity rhs)

		if (boolean == False)
		    this.Parent = parent
		    return
		endif
        

		UnityEngine.Debug.LogError("Trying to attach to Entity.Null") //(Object message)
		System.Exception exception = new System.Exception()

		exception..ctor("Trying to attach to Entity.Null") //(String message)



Type: PositionWidget


	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.PositionWidget
	System.Collections.Generic.List`1<UnityEngine.Vector3> get_PositionList()
		System.Collections.Generic.List`1<UnityEngine.Vector3> _Positions = this._Positions
		return _Positions



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.PositionWidget
	System.Void .ctor(System.String name, System.Collections.Generic.List`1<UnityEngine.Vector3> posListPtr, ProjectM.StunDebug.PositionDrawType drawType, UnityEngine.Color color)
		System.Int32 local6 = drawType.value__

		base..ctor()
		this._Positions = posListPtr
		this._DrawType = local6
		this._Color = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.PositionWidget
	System.Void DrawInWorld(UnityEngine.Camera camera)



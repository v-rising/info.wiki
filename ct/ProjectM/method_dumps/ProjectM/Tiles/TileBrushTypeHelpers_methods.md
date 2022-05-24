Type: TileBrushTypeHelpers


	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileBrushTypeHelpers
	static System.Int32 get_Count()
		System.Int32 Count = ProjectM.Tiles.TileBrushTypeHelpers.<Count>k__BackingField
		return Count



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileBrushTypeHelpers
	static System.Void set_Count(System.Int32 value)
		ProjectM.Tiles.TileBrushTypeHelpers.<Count>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileBrushTypeHelpers
	static System.Void Initialize()

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'TileBrushType' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.String[] names = System.Enum.GetNames(typeFromHandle) //(Type enumType)
		ProjectM.Tiles.TileBrushTypeHelpers._BrushNames = names
		System.String[] _BrushNames = ProjectM.Tiles.TileBrushTypeHelpers._BrushNames
		System.Int32 length = _BrushNames.Length
		ProjectM.Tiles.TileBrushTypeHelpers.<Count>k__BackingField = length
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileBrushTypeHelpers
	static System.String GetName(ProjectM.Tiles.TileBrushType brushType)
		System.Int32 local1 = brushType.value__
		System.String[] _BrushNames = ProjectM.Tiles.TileBrushTypeHelpers._BrushNames
		System.String string = _BrushNames[local1]
		return string
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileBrushTypeHelpers
	static UnityEngine.Color GetColor(ProjectM.Tiles.TileBrushType brushType)
		UnityEngine.Color[] _Colors = ProjectM.Tiles.TileBrushTypeHelpers._Colors
		il2cppMethodInfo += il2cppMethodInfo
		brushType.value__ = 
		return brushType
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileBrushTypeHelpers
	static System.Void .cctor()
		System.Int64 local0 = 7
		UnityEngine.Color[] local1 = new UnityEngine.Color[7]

		UnityEngine.Color white = UnityEngine.Color.white
		local1[0] = constant9

		UnityEngine.Color blue = UnityEngine.Color.blue
		local1[2] = constant12

		UnityEngine.Color green = UnityEngine.Color.green
		local1[4] = constant15

		UnityEngine.Color red = UnityEngine.Color.red
		local1[6] = constant18

		UnityEngine.Color magenta = UnityEngine.Color.magenta
		local1[8] = constant21

		UnityEngine.Color cyan = UnityEngine.Color.cyan
		local1[10] = constant24

		UnityEngine.Color yellow = UnityEngine.Color.yellow
		local1[12] = constant27
		 += 8
		ProjectM.Tiles.TileBrushTypeHelpers._BrushNames = local1
		throw new System.NullReferenceException()



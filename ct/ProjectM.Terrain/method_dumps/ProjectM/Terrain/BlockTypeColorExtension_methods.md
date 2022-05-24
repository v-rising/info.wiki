Type: BlockTypeColorExtension


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockTypeColorExtension
	static UnityEngine.Color GetColor(ProjectM.Terrain.BlockType blockType)

		ProjectM.Terrain.BlockTypeColorAttribute attributeOfType = ProjectM.EnumHelper.GetAttributeOfType<ProjectM.Terrain.BlockTypeColorAttribute>()

		if (attributeOfType == 0)

		    UnityEngine.Color magenta = UnityEngine.Color.magenta
		    blockType.value__ = constant10
		    return blockType
		endif
        
		UnityEngine.Color color = attributeOfType.Color
		blockType.value__ = color
		return blockType



{
  "m_GameObject": {
    "m_FileID": 0,
    "m_PathID": 0
  },
  "m_Enabled": 1,
  "m_Script": {
    "m_FileID": 1,
    "m_PathID": 998797870464834576
  },
  "m_Name": "new-comment-node",
  "_Version": 0,
  "_IsExposed": 0,
  "_ExposeIdentifier": "",
  "_Guid": "5864c458-6648-4e4d-9b8a-4294e3632dec",
  "_Parent": {
    "m_FileID": 0,
    "m_PathID": 2789473865649041317
  },
  "_Name": "new-comment-node",
  "_Enabled": 1,
  "_IsInfinite": 0,
  "_Sequence": {
    "m_FileID": 0,
    "m_PathID": -9094305477437783275
  },
  "_CommentText": "Fetch the input bone/location, generally this is a 0 duration node to only fetch the bone a single frame and not update the position afterwards, however in some cases such as Melee attacks with differentiating MoE of animation and FX we sometimes need to update the FX location during the cast when the character is moving while starting the effect. This can be done by overriding :\n\nFX_Execute_UpdatePositionDuration"
}
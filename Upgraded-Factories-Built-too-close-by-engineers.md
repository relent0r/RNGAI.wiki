https://github.com/FAForever/fa/pull/738/changes

This is the PR that caused it.

SetCollisionShape is not getting the original blueprint specs.

unit.lua

Find
self:RevertCollisionShape()

and

built:SetCollisionShape('None')
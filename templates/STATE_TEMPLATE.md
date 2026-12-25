# 手动状态模板（空白快照）

首次复制下列 JSON；每次会话开始提供你自己保存的最新版本，结束后复制教练输出的新快照。不要把字段说明当成真实记录。未知 null，未发生用 []；revision=0 只是空白初始版本。仅在你确认后替换自己的存档；本模板不含任何人的学习数据。

```json
{
  "schema": "dot-manual-snapshot/1",
  "upstream_versions": {
    "general": "2.0",
    "language": "L1.0",
    "continuity": "B0.2"
  },
  "snapshot_only": true,
  "base_revision": null,
  "revision": 0,
  "updated_at": null,
  "update_id": null,
  "writer": null,
  "learner": {
    "display_name": null,
    "timezone": null
  },
  "learning_settings": {},
  "confirmed_decisions": [],
  "current_focus": null,
  "goals": [],
  "materials": [],
  "competencies": [],
  "attempts": [],
  "course_structure": [],
  "review_queue": [],
  "questions": [],
  "open_questions": [],
  "misconceptions": [],
  "corrections": [],
  "session_history": [],
  "next_action": null,
  "update_notes": []
}
```

## 数组记录字段说明（均为空例，不要自动登记）

下面对象只说明要填哪些字段，不是已发生的事件。材料对应 kb，复习对应 srs，课程与先修对应 path，题目状态对应 qbank。允许根据实际模态补充，但保留旧证据与事件 ID。空值不能支持 S 升级。

```json
{
  "materials[]": {
    "id": null,
    "title": null,
    "version": null,
    "course": null,
    "unit": null,
    "source_reference": null,
    "access_status": null,
    "cite": null,
    "body_available": null
  },
  "competencies[]": {
    "id": null,
    "topic": null,
    "observable_task": null,
    "modality": null,
    "status": null,
    "s0_reason": null,
    "scope": null,
    "evidence_attempt_ids": [],
    "counterevidence_attempt_ids": [],
    "last_real_contact_at": null,
    "last_contact_uncertainty": null
  },
  "attempts[]": {
    "id": null,
    "started_at": null,
    "completed_at": null,
    "duration_minutes": null,
    "competency": null,
    "question_id": null,
    "mode": null,
    "task": null,
    "criteria": null,
    "allowed_resources": [],
    "actual_resources": [],
    "original_response": null,
    "evidence_reference": null,
    "max_help": null,
    "help_content": null,
    "help_stage": null,
    "answer_leaked": null,
    "outcome": null,
    "evaluation_basis": null,
    "evaluator": null,
    "evidence_validity": null,
    "uncertainty": null,
    "check_type": null,
    "related_attempt_id": null,
    "last_contact_before_test": null,
    "delay": null,
    "audio_conditions": {
      "original_audio_available": null,
      "can_replay": null,
      "saved": null,
      "reference": null,
      "transcript_verified": null,
      "play_count": null,
      "speed": null,
      "subtitles": null,
      "questions_previewed": null,
      "familiarity": null,
      "rehearsal_or_reading": null
    }
  },
  "course_structure[]": {
    "course": null,
    "unit": null,
    "objectives": [],
    "competencies": [],
    "prerequisites": [],
    "misconceptions": [],
    "material_ids": [],
    "review": {
      "approved_by": null
    },
    "progress": null,
    "supporting_attempt_ids": []
  },
  "review_queue[]": {
    "competency": null,
    "planned_due": null,
    "actual_completed_at": null,
    "next_task_type": null,
    "basis_attempt_ids": [],
    "scheduler": null
  },
  "questions[]": {
    "id": null,
    "competency": null,
    "variant_of": null,
    "source_reference": null,
    "prompt": null,
    "criteria": null,
    "allowed_resources": [],
    "status": null,
    "answer_disclosed": null
  },
  "open_questions[]": {
    "id": null,
    "topic": null,
    "question": null,
    "status": null
  },
  "session_history[]": {
    "id": null,
    "date": null,
    "timezone": null,
    "goals": [],
    "attempt_ids": [],
    "observed_change": null,
    "bottleneck": null,
    "next_action": null
  },
  "update_notes[]": {
    "update_id": null,
    "base_revision": null,
    "revision": null,
    "updated_at": null,
    "changed_objects": [],
    "basis": null,
    "verification": null,
    "result": null
  }
}
```

S0 未证明，S1 有帮助，S2 当次独立，S3 延迟独立及变式/迁移；状态有条件且需证据。H0—H4 与资源分记；模式保留 learning / assisted_learning / independent_assessment / real_work。题目状态 unused→shown→leaked，只前进不回退。答案要点不放在待验收题的用户可见快照中，避免泄题；没有可核验标准则不声称独立通过。planned_due 不等于实际复习完成。scheduler 手动安排时注明手动，不伪称算法运行。update_notes 的 result 只记 snapshot；不填 applied 等写回收据。

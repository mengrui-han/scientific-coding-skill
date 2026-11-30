# Deep Learning Engineering Reference

Read this file when implementing or modifying datasets, transforms, models,
losses, training loops, evaluation, inference, or performance-sensitive code.

## 1. Data and Dataset Handling

- Inspect dataset structure, labels, units, dimensions, and missing-value
  conventions before implementing a loader.
- Keep raw data immutable. Write derived data to a separate location.
- Preserve sample-to-label correspondence through filtering, shuffling,
  batching, and augmentation.
- Make train/validation/test split logic explicit and preserve split records
  when comparisons across runs depend on them.
- Prevent leakage: split before fitting learned preprocessing; estimate
  normalization statistics and other learned transforms from training data
  only.
- Apply augmentation only where scientifically and methodologically valid.
- Keep training and evaluation preprocessing consistent except for
  intentionally different operations such as training-only augmentation.
- Do not silently discard samples or labels. Report exclusions when they
  affect dataset composition or interpretation.
- Avoid loading an entire large dataset into memory unless the dataset size
  and access pattern justify it.

## 2. Model Implementation

- Inspect existing model definitions and tensor conventions before changing
  architecture.
- Make input/output shapes and important dimension semantics clear.
- Keep architecture definitions separate from training orchestration when
  this separation improves clarity.
- Prefer straightforward modules and functions over elaborate registries,
  factories, or inheritance hierarchies.
- Preserve parameter names and checkpoint compatibility when practical.
  If compatibility must change, explain the migration implications.
- Make initialization, normalization, masking, padding, and output activation
  choices explicit when they affect behavior.
- Avoid unnecessary tensor copies, repeated conversions, and device transfers.
- Do not silently change model behavior while performing a refactor.

## 3. Training Loop

- Handle `model.train()` and `model.eval()` explicitly at the correct stages.
- Clear gradients at the intended point in each optimization step.
- Keep loss reduction, target shape, masking, and weighting consistent with
  the intended objective.
- Make gradient accumulation, clipping, mixed precision, and distributed
  training behavior explicit when used.
- Use `torch.no_grad()` or `torch.inference_mode()` for inference/evaluation
  when appropriate.
- Ensure scheduler stepping follows the scheduler's intended semantics.
- Track the metric used for checkpoint selection and state its direction
  (minimize or maximize).
- Save enough state to resume when resumable training is a requirement:
  model, optimizer, scheduler, AMP scaler if used, epoch/step, and relevant
  sampler or RNG state when needed.
- Avoid changing batch size, loss reduction, gradient accumulation, or
  evaluation frequency as an incidental optimization.

## 4. Evaluation and Scientific Comparisons

- Keep test data out of model selection and hyperparameter tuning.
- Use the same evaluation protocol when comparing methods or ablations.
- Make metric definitions, aggregation levels, and units explicit.
- Check whether metrics are computed per sample, per batch, or globally;
  these can produce different results.
- Report relevant variability or uncertainty when the experimental design
  supports it.
- Do not compare results produced with materially different data splits,
  preprocessing, budgets, or evaluation protocols without disclosing this.
- Preserve baseline implementations and configurations when comparisons
  depend on them.
- Avoid presenting a single favorable run as evidence of robust improvement
  when seed or run variability matters.

## 5. Numerical and Device Correctness

- Check tensor shape, dtype, device, and numerical range at meaningful
  interfaces.
- Be attentive to broadcasting, reduction dimensions, masking, and
  precision-sensitive operations.
- Use stable numerical formulations where there is a known risk.
- Do not add casts or clamps merely to silence errors; understand whether they
  alter the intended mathematics.
- Test forward and backward behavior for changed differentiable components.
- When using mixed precision, check that the loss and gradients remain
  numerically meaningful for the task.

## 6. Performance

- Establish a correct baseline before optimization.
- Profile the actual bottleneck rather than guessing.
- Consider data loading, CPU-GPU transfer, synchronization, memory use, and
  model computation separately.
- Use caching, prefetching, compilation, mixed precision, or parallelism only
  when there is a measured or well-founded benefit.
- Report the hardware and measurement conditions for meaningful performance
  comparisons.
- Do not trade numerical correctness or experimental comparability for
  unverified speed improvements.

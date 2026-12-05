Combined pothole dataset - 29 November 2026

229 camera pairs (458 original 1920 x 1080 JPEG images).
Cam1 and Cam2 use matching filenames. pair_name omits .jpg.

ground_truth.csv columns:
pair_name,pothole_count,length_cm,width_cm,depth_cm,cam1_xmin,cam1_ymin,cam1_xmax,cam1_ymax,cam2_xmin,cam2_ymin,cam2_xmax,cam2_ymax

Coordinates use integer pixel edges in the original images: top-left origin, x right, y down, [xmin,ymin,xmax,ymax) with exclusive xmax/ymax. Photos have no drawn boxes and are unchanged byte-for-byte.

Follow-up review added 70 previously blank camera coordinate sets. 393 images now have coordinates: 195 pairs in both cameras, 3 pairs in one camera, and 31 pairs in neither. 65 camera records remain blank because no defensible matching target could be located. Per-image reasons are in extraction_metadata.json under coordinate_completion_review.remaining and pairs[].target_coordinates.

New coordinates are visual estimates. Some locate visible cracks, repair patches, closed covers/damaged rims, road-verge paving loss, or an occluded marker footprint. These candidate regions are not verified open potholes. Descriptions and review status are retained in metadata, without adding CSV columns. Check estimated_candidate_region entries before using them as confirmed positive pothole labels. Flood water, litter, plants, and dashboard reflections were not assigned arbitrary pothole coordinates.

One selected target per camera is annotated; other visible holes may be unlabelled. pothole_count is the prior group-level value, not the number of boxes. A blank coordinate is unavailable, not a negative example.

All five non-coordinate CSV fields and all previously populated coordinates were preserved in this follow-up. Earlier length/width/depth revisions are visual guesses in centimetres, especially depth, not measured physical ground truth. Their original values and provenance remain under visual_gt_review and annotation_generation. Association of newly located regions to size values is inferred, not independently verified.

Source videos and source datasets are unchanged. ZIP contains the same Cam1/Cam2 photos, this CSV, README, and extraction metadata.

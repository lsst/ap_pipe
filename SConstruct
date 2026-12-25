# -*- python -*-
import os

from lsst.sconsUtils import scripts, targets
from lsst.sconsUtils.state import env
from lsst.sconsUtils.utils import libraryLoaderEnvironment
from SCons.Script import Default, AddPostAction, Delete


# Python-only package
# Force shebang and policy to come first so the file first appears in the bin
# directory before it is used. This is required to run on macos.
PKG_ROOT = env.ProductDir("ap_pipe")

additional_fakes_tasks = os.path.join(
    PKG_ROOT,
    "pipelines",
    "_ingredients",
    "injection",
    "PostInjectedTasksApPipe.yaml",
)
ap_pipe_with_fakes_path = os.path.join(
    PKG_ROOT,
    "pipelines",
    "_ingredients",
    "ApPipeWithFakes.yaml"
)
intermediate_ap_pipe_with_fakes_path = os.path.join(
    PKG_ROOT,
    "pipelines",
    "_ingredients",
    "intermediate_ApPipeWithFakes.yaml"
)
template_injection_stub = os.path.join(
    PKG_ROOT,
    "pipelines",
    "_ingredients",
    "injection",
    "injectTemplate.yaml",
)

subset_names = ["apPipe", "prompt"]

intermediate_ap_pipe_with_fakes = env.Command(
    target=intermediate_ap_pipe_with_fakes_path,
    source=os.path.join(PKG_ROOT, "pipelines", "_ingredients", "ApPipe.yaml"),
    action=" ".join(
        [
            libraryLoaderEnvironment(),
            f"make_injection_pipeline  -t template_detector -r $SOURCE -f $TARGET ",
            f"-i {template_injection_stub} ",
            " ".join(f"-s {subset_name}" for subset_name in subset_names),
            f"--prefix 'injectedTemplate_' -c parameters:apdb_config='-' --overwrite ",
        ]
    ),
)
ingredients_ap_pipe_with_fakes = env.Command(
    target=ap_pipe_with_fakes_path,
    source=intermediate_ap_pipe_with_fakes_path,
    action=" ".join(
        [
            libraryLoaderEnvironment(),
            f"make_injection_pipeline  -t preliminary_visit_image -r $SOURCE -f $TARGET "
            f"-a {additional_fakes_tasks} ",
            " ".join(f"-s {subset_name}" for subset_name in subset_names),
            f"--config injectVisit:external_psf=False ",
            f"--config injectVisit:external_photo_calib=False ",
            f"--config injectVisit:external_wcs=False ",
            # injectVisit writes a legacy Exposure whatever image type the
            # rest of the pipeline uses, and an Exposure carries no
            # observation info for buildTemplate to record on a converted
            # template, so the fakes pipeline runs in legacy mode until
            # source_injection is converted.
            f"-c parameters:image_type=legacy ",
            # These two connections name a component of an lsst.images type
            # directly, so the parameter cannot switch them.
            f"--config buildTemplate:connections.wcs=preliminary_visit_image.wcs ",
            f"--config filterDiaSource:connections.diffImVisitInfo=difference_image.visitInfo ",
            f"--prefix 'fakes_' -c parameters:apdb_config='-' --overwrite ",
        ]
    ),
)

# One BPS submission per step of the Daytime campaign. Paths are relative to
# the package root so that the generated file's header names them as a user
# would find them under $AP_PIPE_DIR.
daytime_bps_steps = {
    os.path.join("bps", "LSSTCam", "bps_Daytime.yaml"): "AP_PIPE_STAGE_1",
    os.path.join("bps", "LSSTCam", "bps_Daytime-DECam-templates.yaml"): "AP_PIPE_DECAM",
    os.path.join("bps", "LSSTCam", "bps_Daytime.yaml"): "AP_PIPE_STAGE_2",
}
daytime_bps = []
for daytime_bps_path, step in daytime_bps_steps.items():
    daytime_bps += env.Command(
        target=daytime_bps_path,
        source=os.path.join("scripts", "LSSTCam", "ap_daytime_cm_campaign.yaml"),
        action=f"{libraryLoaderEnvironment()} python -m lsst.ap.pipe.cmCampaignToBps $SOURCE $TARGET "
        f"--step {step}",
    )
env.Depends(daytime_bps, os.path.join("python", "lsst", "ap", "pipe", "cmCampaignToBps.py"))

Default([ingredients_ap_pipe_with_fakes] + daytime_bps)
# Delete intermediate after final is successfully built
env.Clean(ingredients_ap_pipe_with_fakes, intermediate_ap_pipe_with_fakes_path)
AddPostAction(ingredients_ap_pipe_with_fakes, Delete(intermediate_ap_pipe_with_fakes_path))

targetList = (
    "version",
    "shebang",
    "policy",
    ap_pipe_with_fakes_path,
    *daytime_bps_steps,
) + scripts.DEFAULT_TARGETS

scripts.BasicSConstruct(
    "ap_pipe", disableCc=True, noCfgFile=True, defaultTargets=targetList,
)

env.Depends(ap_pipe_with_fakes_path, targets["version"])
env.Depends(targets["tests"], ap_pipe_with_fakes_path)

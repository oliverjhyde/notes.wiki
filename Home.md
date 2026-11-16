Tools.UI.drawnowProperly();
figPx  = getpixelposition(fig);
parPx  = getpixelposition(ax(i).Parent, true);
pixPos = getpixelposition(ax(i), true);
fprintf('fig   : Units=%s Pos=[%s] px=[%s]\n', fig.Units, num2str(fig.Position), num2str(figPx));
fprintf('parent: %s px=[%s]\n', class(ax(i).Parent), num2str(parPx));
fprintf('ax    : Pos=[%s] Inner=[%s] Outer=[%s]\n', num2str(ax(i).Position), ...
    num2str(ax(i).InnerPosition), num2str(ax(i).OuterPosition));
fprintf('ax.Position .* parent px = [%s], pixPos = [%s]\n', ...
    num2str(ax(i).Position .* parPx([3 4 3 4])), num2str(pixPos));

% Nudge test: force a re-layout by resizing the figure and back
pos0 = fig.Position;
fig.Position(3:4) = pos0(3:4) * 1.01;
drawnow;
fig.Position = pos0;
Tools.UI.drawnowProperly();
fprintf('after nudge: pixPos = [%s]\n', num2str(getpixelposition(ax(i), true)));
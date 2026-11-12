'''
classdef JsHost < handle
    properties (SetAccess = private)
        Html
        Ready = false
    end
    methods
        function obj = JsHost(fig)
            obj.Html = uihtml(fig, 'Position', [0 0 1 1], 'Tag', 'JsHostBridge', ...
                'HTMLSource', JsHost.page(), ...
                'HTMLEventReceivedFcn', @(~,e) obj.onEvent(e));
            tic
            while ~obj.Ready && toc < 5
                pause(0.05);
            end
        end
        function executeJS(obj, js)
            sendEventToHTMLSource(obj.Html, 'exec', char(js));
        end
        function setMinSize(~, ~)
            % Not possible without a window object; intentionally a no-op.
        end
        function delete(obj)
            if ~isempty(obj.Html) && isvalid(obj.Html)
                delete(obj.Html)
            end
        end
    end
    methods (Access = private)
        function onEvent(obj, e)
            switch e.HTMLEventName
                case 'probe'
                    obj.Ready = true;
                    fprintf('JsHost probe: %s\n', string(e.HTMLEventData));
                case 'error'
                    warning('JsHost:js', 'JS error: %s', string(e.HTMLEventData));
            end
        end
    end
    methods (Static, Access = private)
        function s = page()
            s = ['<html><body><script>' ...
                'function setup(c){' ...
                'c.addEventListener("exec",function(e){' ...
                'try{window.parent.eval(e.Data);}catch(err){c.sendEventToMATLAB("error",String(err));}});' ...
                'try{c.sendEventToMATLAB("probe","OK: "+window.parent.document.title);}' ...
                'catch(err){c.sendEventToMATLAB("probe","BLOCKED: "+String(err));}' ...
                '}</script></body></html>'];
        end
    end
end
'''
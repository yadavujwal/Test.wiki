        String emojiPattern = "[\\p{InEmoticons}\\p{InDingbats}\\p{InMiscellaneousSymbolsAndPictographs}\\p{InSupplementalSymbolsAndPictographs}\\p{InSymbolsAndPictographsExtendedA}\\p{InSymbolsAndPictographsExtendedB}\\p{InTransportAndMapSymbols}]";
        Pattern pattern = Pattern.compile(emojiPattern);
        Matcher matcher = pattern.matcher(input);
        return matcher.replaceAll("");